### First

自定义一个view controller，将ui做成alert一样。

### Second

写一个UIView的extions

```
import UIKit

extension UIViewController {

    func showCustomAlertWith(message: String, descMsg: String, itemimage: UIImage?, actions: [String: () -> Void]?) {
        let alertVC = CommonAlertVC.init(nibName: "CommonAlertVC", bundle: nil)
        alertVC.message = message
        alertVC.actionDic = actions
        alertVC.descriptionMessage = descMsg
        alertVC.imageItem = itemimage
        //Present
        alertVC.modalTransitionStyle = .crossDissolve
        alertVC.modalPresentationStyle = .overCurrentContext
        self.present(alertVC, animated: true, completion: nil)
    }
}
```

完整代码：  
https://github.com/krishnads/KCustomAlert