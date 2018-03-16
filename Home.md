# Presentation
## Broad Overview
### Architecture
[iOS Architecture Patterns – iOS App Development – Medium](https://medium.com/ios-os-x-development/ios-architecture-patterns-ecba4c38de52)
### Networking
[Moya/Basic.md at master · Moya/Moya · GitHub](https://github.com/Moya/Moya/blob/master/docs/Examples/Basic.md)
[GitHub - mxcl/PromiseKit: Promises for Swift & ObjC](https://github.com/mxcl/PromiseKit)
### Dependencies
[CocoaPods.org](https://cocoapods.org/)
### UI
[GitHub - SnapKit/SnapKit: A Swift Autolayout DSL for iOS & OS X](https://github.com/SnapKit/SnapKit)
### Testing/Debugging
Image Diffing
https://www.objc.io/issues/15-testing/snapshot-testing/
Unit
UIAutomation
CharlesProxy
Xcode Debugger
iOS Simulator
### Experimentation
[Firebase Remote Config iOS Sample App Walkthrough  |  Firebase](https://firebase.google.com/docs/remote-config/ios)

## Building a crypto price tracker
Adapted from [GitHub - acegreen/Bitcoin-Sample-iOS-App](https://github.com/acegreen/Bitcoin-Sample-iOS-App)
### Podfile
```
  pod 'SwiftyJSON'
```
### Parsing JSON + Update UI
```
 func updateCurrentValue(from bitcoinJSONResults: JSON) {
        
        print(bitcoinJSONResults)
        
        let bpi = bitcoinJSONResults["bpi"]
        let currencySymbol = "USD"
        let currency = bpi[currencySymbol ?? ""]
        var rawRate = currency["rate"] .rawString() ?? "0"
        let rate = Float(rawRate.replacingOccurrences(of: ",", with: ""))
        
        DispatchQueue.main.async(execute: { () -> Void in
         //  self.bitcoinValueLabel.text = "\(currencySymbol) \(rate.doubleValue.roundTo(places: 2))"
         //   self.currentValue = rate.doubleValue.roundTo(places: 2)
        })
    }
```

### Fetch Prices and Return JSON
```
 func queryUpdateCurrentValue() {
        queryCurrentValue { (resultsJSON) in
            self.updateCurrentValue(from: resultsJSON)
        }
    }
    
    func queryCurrentValue(_ completion: @escaping (JSON) -> Void) {
        
        let queryLink = "https://api.coindesk.com/v1/bpi/currentprice.json"

        
        // Fetch new data
        fetchUrl(queryLink) { (result) in
            
            do {
                
                let bitcoinResults = try result()
                
                let bitcoinJSONResults = try JSON(data: bitcoinResults)
                
                completion(bitcoinJSONResults)
                
            } catch {
                //TO-DO: Alert users no data found
            }
        }
    }
```

### Parse response and update UI
```
    func updateCurrentValue(from bitcoinJSONResults: JSON) {
        
        print(bitcoinJSONResults)
        
        let bpi = bitcoinJSONResults["bpi"]
        let currencySymbol = "USD"
        let currency = bpi[currencySymbol ?? ""]
        var rawRate = currency["rate"] .rawString() ?? "0"
        let rate = Float(rawRate.replacingOccurrences(of: ",", with: ""))
        
        DispatchQueue.main.async(execute: { () -> Void in
         //  self.bitcoinValueLabel.text = "\(currencySymbol) \(rate.doubleValue.roundTo(places: 2))"
         //   self.currentValue = rate.doubleValue.roundTo(places: 2)
        })
    }  
``` 

### Fetch URL
```
    func fetchUrl(_ urlString: String, completionHandler: @escaping (_ result: () throws -> Data) -> Void) -> Void {
        
        if let queryUrl: URL = URL(string: urlString) {
            
            let session = URLSession.shared
            
            let task = session.dataTask(with: queryUrl, completionHandler: { (queryData, response, error) -> Void in
                
                guard error == nil else { return completionHandler({throw Errors.requestError}) }
                
                guard queryData != nil, let queryData = queryData else {
                    return completionHandler({throw Errors.noDataError})
                }
                
                return completionHandler({ queryData })
            })
            task.resume()
        }
    }

```

### Error types
```
    enum Errors:Error {
        case requestError
        case noDataError
    }
```