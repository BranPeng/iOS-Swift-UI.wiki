#### SimpleToast.swift

```
import UIKit

@available(iOS 10.0, *)
public class SimpleToast: UIView {
	// MARK: - Global Static Constants
	fileprivate static let ShowDuration: Double = 3.0
	fileprivate static let BackgroundColor: UIColor = UIColor.init(red: 50 / 255.0, green: 65 / 255.0, blue: 117 / 255.0, alpha: 1.0)
	fileprivate static let BeginningAlpha: CGFloat = 1.0
	fileprivate static let MessageFont: UIFont = UIFont.boldSystemFont(ofSize: 15)
	fileprivate static let MessageColor: UIColor = UIColor.white

	// MARK: - Global Variables
	fileprivate var currentView: UIView!
	fileprivate var toastLabel: UILabel = UILabel(frame: CGRect(x: 0, y: 0, width: 0, height: 0))
	public var showDuration: Double = SimpleToast.ShowDuration
	public var message: String = ""

	// MARK: - Initialization
	init(message: String) {
		super.init(frame: CGRect(x: 0, y: 0, width: 0, height: 0))

		if self.viewNotReady() {
			return
		}

		self.message = message
		self.setupView()
		self.setupAutoLayout()
	}

	required init?(coder aDecoder: NSCoder) {
		super.init(coder: aDecoder)
	}

	// MARK: - Customizable Variables
	public var backColor: UIColor = SimpleToast.BackgroundColor {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.backgroundColor = backColor
			}
		}
	}

	public var beginningAlpha: CGFloat = SimpleToast.BeginningAlpha {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.alpha = beginningAlpha
			}
		}
	}

	public var messageFont = SimpleToast.MessageFont {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.toastLabel.font = messageFont
			}
		}
	}

	public var messageColor = SimpleToast.MessageColor {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.toastLabel.textColor = messageColor
			}
		}
	}

	// MARK: - Setup
	// cannot use when keywindow is nil
	func viewNotReady() -> Bool {
		return UIApplication.shared.keyWindow == nil
	}

	func setupView() {
		self.currentView = UIApplication.shared.keyWindow?.rootViewController?.view

		// Setup View
		self.backgroundColor = self.backColor
		self.layer.cornerRadius = 10
		self.alpha = self.beginningAlpha
		self.clipsToBounds = true

		// Setup Label
		self.toastLabel.backgroundColor = UIColor.clear
		self.toastLabel.textColor = self.messageColor
		self.toastLabel.textAlignment = NSTextAlignment.center
		self.toastLabel.numberOfLines = 0
		self.toastLabel.text = self.message
		self.toastLabel.font = self.messageFont
		self.addSubview(self.toastLabel)

		self.currentView.addSubview(self)
	}

	func setupAutoLayout() {
		self.translatesAutoresizingMaskIntoConstraints = false
		self.toastLabel.translatesAutoresizingMaskIntoConstraints = false

		self.leadingAnchor.constraint(equalTo: self.currentView.leadingAnchor, constant: 16).isActive = true
		self.trailingAnchor.constraint(equalTo: self.currentView.trailingAnchor, constant: -16).isActive = true
		self.bottomAnchor.constraint(equalTo: self.currentView.bottomAnchor, constant: -30).isActive = true

		self.toastLabel.topAnchor.constraint(equalTo: self.topAnchor, constant: 16).isActive = true
		self.toastLabel.bottomAnchor.constraint(equalTo: self.bottomAnchor, constant: -16).isActive = true
		self.toastLabel.leadingAnchor.constraint(equalTo: self.leadingAnchor, constant: 16).isActive = true
		self.toastLabel.trailingAnchor.constraint(equalTo: self.trailingAnchor, constant: -16).isActive = true
	}

	// MARK: - SimpleToast Usage
	public func show() {
		if viewNotReady() {
			return
		}

		UIView.animate(withDuration: self.showDuration, animations: {
			self.alpha = 0.0
		}, completion: {
			(isBool) -> Void in
			self.removeFromSuperview()
		})
	}
}
```

#### BottomUpTable.swift

```
import UIKit

@available(iOS 10.0, *)
public class BottomUpTable: UIViewController, UITableViewDelegate, UITableViewDataSource {
	public typealias SelectHandler = (BottomUpTableCell) -> ()

	// MARK: - Global Static Constants
	fileprivate static let HeaderViewWidth: CGFloat = UIScreen.main.bounds.size.width
	fileprivate static let HeaderViewHeight: CGFloat = 45
	fileprivate static let TableViewWidth: CGFloat = UIScreen.main.bounds.size.width
	fileprivate static let TableViewHeight: CGFloat = 250
	fileprivate static let TableRowHeight: CGFloat = 45
	fileprivate static let HeaderViewBackgroundColor: UIColor = UIColor(red: 247 / 255, green: 247 / 255, blue: 247 / 255, alpha: 1.0)
	fileprivate static let TableViewBackgroundColor: UIColor = UIColor.white
	fileprivate static let HeaderViewTitleLabelTextColor: UIColor = UIColor(red: 51 / 255, green: 51 / 255, blue: 51 / 255, alpha: 1.0)
	fileprivate static let TableViewCellLabelTextColor: UIColor = UIColor(red: 85 / 255, green: 85 / 255, blue: 85 / 255, alpha: 1.0)
	fileprivate static let ShowDuration: Double = 0.3
	fileprivate static let HideDuration: Double = 0.3
	fileprivate static let BackgroundAlpha: CGFloat = 0.5

	// MARK: - Global Variables
	fileprivate var previousWindow: UIWindow!
	fileprivate var contentViewWindow: UIWindow!
	fileprivate var backgroundView: UIView!
	fileprivate var contentView: UIView!
	fileprivate var headerView: UIView!
	fileprivate var headerViewTitleLabel: UILabel!
	fileprivate var headerViewCloseButton: UIButton!
	fileprivate var tableView: UITableView!

	fileprivate var headerViewWidth: CGFloat = BottomUpTable.HeaderViewWidth
	fileprivate var headerViewHeight: CGFloat = BottomUpTable.HeaderViewHeight
	public var selectHandler: SelectHandler?
	public var tableViewWidth: CGFloat = BottomUpTable.TableViewWidth
	public var tableViewHeight: CGFloat = BottomUpTable.TableViewHeight
	public var tableRowHeight: CGFloat = BottomUpTable.TableRowHeight
	public var tableViewCellLabelTextColor: UIColor = BottomUpTable.TableViewCellLabelTextColor
	public var headerViewTitle: String = ""

	public var dataArray: [String] = [] // data array to show in the table view

	// outside touch gesture
	public var tapOutsideTouchGestureRecognizer: UITapGestureRecognizer = UITapGestureRecognizer()

	// MARK: - Customizable Variables
	public var allowTouchOutsideToDismiss: Bool = true {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				if allowTouchOutsideToDismiss == true {
					weakSelf.tapOutsideTouchGestureRecognizer.addTarget(weakSelf, action: #selector(BottomUpTable.dismissView))
				} else {
					weakSelf.tapOutsideTouchGestureRecognizer.removeTarget(weakSelf, action: #selector(BottomUpTable.dismissView))
				}
			}
		}
	}

	public var backgroundAlpha: CGFloat = BottomUpTable.BackgroundAlpha {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.backgroundView.alpha = backgroundAlpha
			}
		}
	}

	public var headerViewBackgroundColor: UIColor = BottomUpTable.HeaderViewBackgroundColor {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.headerView.backgroundColor = headerViewBackgroundColor
			}
		}
	}

	public var headerViewTitleLabelTextColor: UIColor = BottomUpTable.HeaderViewTitleLabelTextColor {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.headerViewTitleLabel.textColor = headerViewTitleLabelTextColor
			}
		}
	}

	public var tableViewSeperatorStyle: UITableViewCell.SeparatorStyle = .singleLine {
		didSet {
			weak var weakSelf = self
			if let weakSelf = weakSelf {
				weakSelf.tableView.separatorStyle = tableViewSeperatorStyle
			}
		}
	}

	// MARK: - Initialization
	init(title: String, dataArray: Array<String>?, completion selectHandler: SelectHandler?) {
		super.init(nibName: nil, bundle: nil)

		self.headerViewTitle = title

		if let dataArray = dataArray {
			self.dataArray = dataArray
		} else {
			self.dataArray = []
		}

		self.selectHandler = selectHandler
		self.setupViews()
		self.setupWindow()
		self.setupAutoLayout()
	}

	override init(nibName nibNameOrNil: String?, bundle nibBundleOrNil: Bundle?) {
		super.init(nibName: nibNameOrNil, bundle: nibBundleOrNil)
	}

	required init?(coder aDecoder: NSCoder) {
		super.init(coder: aDecoder)
	}

	// cannot use when keywindow is nil
	func viewNotReady() -> Bool {
		return UIApplication.shared.keyWindow == nil
	}

	func setupWindow() {
		if viewNotReady() {
			return
		}

		let window = UIWindow(frame: (UIApplication.shared.keyWindow?.bounds)!)
		self.contentViewWindow = window
		self.contentViewWindow.backgroundColor = UIColor.clear
		self.contentViewWindow.rootViewController = self
		self.previousWindow = UIApplication.shared.keyWindow
	}

	func setupViews() {
		if viewNotReady() {
			return
		}

		self.view = UIView(frame: (UIApplication.shared.keyWindow?.bounds)!)

		// Setup Gesture
		if allowTouchOutsideToDismiss == true {
			self.tapOutsideTouchGestureRecognizer.addTarget(self, action: #selector(BottomUpTable.dismissView))
		}

		// Setup Background
		self.backgroundView = UIView(frame: self.view.bounds)
		self.backgroundView.addGestureRecognizer(self.tapOutsideTouchGestureRecognizer)
		self.backgroundView.backgroundColor = UIColor.black
		self.backgroundView.alpha = self.backgroundAlpha
		self.view.addSubview(self.backgroundView)

		// Setup ContentView
		self.contentView = UIView(frame: CGRect(x: 0, y: self.view.bounds.height - (self.tableViewHeight + self.headerViewHeight), width: self.view.bounds.width, height: self.tableViewHeight + self.headerViewHeight))

		// Setup HeaderView
		self.headerViewTitleLabel = UILabel.init()
		self.headerViewCloseButton = UIButton.init(type: .custom)
		self.headerView = UIView(frame: CGRect(x: 0, y: 0, width: self.headerViewWidth, height: self.headerViewHeight))

		self.headerView.backgroundColor = BottomUpTable.HeaderViewBackgroundColor
		self.headerViewTitleLabel.text = self.headerViewTitle
		self.headerViewTitleLabel.font = UIFont.boldSystemFont(ofSize: 18)
		self.headerViewTitleLabel.textColor = BottomUpTable.HeaderViewTitleLabelTextColor
		let closeButtonImage = UIImage(named: "close_button", in: Bundle(for: BottomUpTable.self), compatibleWith: nil)
		self.headerViewCloseButton.setImage(closeButtonImage, for: .normal)
		self.headerViewCloseButton.addTarget(self, action: #selector(dismissView), for: .touchUpInside)

		self.headerView.addSubview(self.headerViewTitleLabel)
		self.headerView.addSubview(self.headerViewCloseButton)
		self.contentView.addSubview(self.headerView)

		// Setup TableView
		self.tableView = UITableView(frame: CGRect(x: 0, y: 0, width: self.tableViewWidth, height: self.tableViewHeight), style: .plain)
		self.tableView.backgroundColor = BottomUpTable.TableViewBackgroundColor
		self.tableView.separatorStyle = self.tableViewSeperatorStyle
		self.tableView.register(BottomUpTableCell.self, forCellReuseIdentifier: BottomUpTableCell.identifierForTableViewCell)
		self.tableView.tableFooterView = UIView() // hide seperator lines where you don't have a data
		self.tableView.delegate = self
		self.tableView.dataSource = self
		self.contentView.addSubview(self.tableView)

		self.contentView.clipsToBounds = true
		self.view.addSubview(self.contentView)
	}

	func setupAutoLayout() {
		// Use Autolayout
		self.backgroundView.translatesAutoresizingMaskIntoConstraints = false
		self.contentView.translatesAutoresizingMaskIntoConstraints = false
		self.headerView.translatesAutoresizingMaskIntoConstraints = false
		self.tableView.translatesAutoresizingMaskIntoConstraints = false
		self.headerViewTitleLabel.translatesAutoresizingMaskIntoConstraints = false
		self.headerViewCloseButton.translatesAutoresizingMaskIntoConstraints = false

		// BackgroundView
		self.backgroundView.topAnchor.constraint(equalTo: self.view.topAnchor).isActive = true
		self.backgroundView.leadingAnchor.constraint(equalTo: self.view.leadingAnchor).isActive = true
		self.backgroundView.trailingAnchor.constraint(equalTo: self.view.trailingAnchor).isActive = true
		self.backgroundView.bottomAnchor.constraint(equalTo: self.view.bottomAnchor).isActive = true

		// ContentView
		self.contentView.leadingAnchor.constraint(equalTo: self.view.leadingAnchor).isActive = true
		self.contentView.trailingAnchor.constraint(equalTo: self.view.trailingAnchor).isActive = true
		self.contentView.bottomAnchor.constraint(equalTo: self.view.bottomAnchor).isActive = true
		self.contentView.heightAnchor.constraint(equalToConstant: self.headerViewHeight).isActive = true

		// HeaderView
		self.headerView.topAnchor.constraint(equalTo: self.contentView.topAnchor).isActive = true
		self.headerView.leadingAnchor.constraint(equalTo: self.contentView.leadingAnchor).isActive = true
		self.headerView.trailingAnchor.constraint(equalTo: self.contentView.trailingAnchor).isActive = true
		self.headerView.heightAnchor.constraint(equalToConstant: self.headerViewHeight).isActive = true

		// HeaderViewTitleLabel
		self.headerViewTitleLabel.centerYAnchor.constraint(equalTo: self.headerView.centerYAnchor).isActive = true
		self.headerViewTitleLabel.leadingAnchor.constraint(equalTo: self.headerView.leadingAnchor, constant: 16).isActive = true

		// HeaderViewCloseButton
		self.headerViewCloseButton.centerYAnchor.constraint(equalTo: self.headerView.centerYAnchor).isActive = true
		self.headerViewCloseButton.trailingAnchor.constraint(equalTo: self.headerView.trailingAnchor, constant: -16).isActive = true
		self.headerViewCloseButton.heightAnchor.constraint(equalToConstant: 32)
		self.headerViewCloseButton.widthAnchor.constraint(equalTo: self.headerViewCloseButton.heightAnchor)

		// TableView
		self.tableView.topAnchor.constraint(equalTo: self.headerView.bottomAnchor).isActive = true
		self.tableView.leadingAnchor.constraint(equalTo: self.contentView.leadingAnchor).isActive = true
		self.tableView.trailingAnchor.constraint(equalTo: self.contentView.trailingAnchor).isActive = true
		self.tableView.bottomAnchor.constraint(equalTo: self.contentView.bottomAnchor).isActive = true
	}

	// MARK: - Life Cycle
	override public func viewDidLoad() {
		super.viewDidLoad()
	}

	override public func viewDidAppear(_ animated: Bool) {
		for constraint in self.contentView.constraints {
			if constraint.firstAttribute == .height {
				constraint.constant = self.headerViewHeight + self.tableViewHeight  // increase height to bottom-up animation
				break
			}
		}

		// bottom-up animation
		UIView.animate(withDuration: BottomUpTable.ShowDuration, animations: { () -> Void in
			self.view.layoutIfNeeded()
		})
	}

	// MARK: - BottomUpTable Usage
	public func show() {
		if viewNotReady() {
			return
		}

		self.contentViewWindow.addSubview(self.view)
		self.contentViewWindow.makeKeyAndVisible()
	}

	@objc func dismissView() {
		let completion = { (complete: Bool) -> Void in
			if complete {
				self.view.removeFromSuperview()
				self.contentViewWindow.isHidden = true
				self.contentViewWindow = nil
				self.previousWindow.makeKeyAndVisible()
				self.previousWindow = nil
			}
		}

		self.view.alpha = 1
		for constraint in self.contentView.constraints {
			if constraint.firstAttribute == .height {
				constraint.constant = self.headerViewHeight // decrease height to top-down animation
				break
			}
		}

		// top-down animation
		UIView.animate(withDuration: BottomUpTable.HideDuration, animations: {
			self.view.alpha = 0
			self.view.layoutIfNeeded()
		}, completion: completion)
	}

	// execute when selected cell
	public func selectCell(_ sender: BottomUpTableCell) {
		if let hanlder = self.selectHandler {
			hanlder(sender)
		}
	}

	// MARK: - TableView Delegate
	public func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
		return self.dataArray.count
	}

	public func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
		return self.tableRowHeight
	}

	public func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
		let cell = tableView.dequeueReusableCell(withIdentifier: BottomUpTableCell.identifierForTableViewCell, for: indexPath) as! BottomUpTableCell
		let row = indexPath.row

		cell.titleLabel.textColor = self.tableViewCellLabelTextColor
		cell.titleLabel.text = self.dataArray[row]

		return cell
	}

	public func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
		let cell = tableView.cellForRow(at: indexPath) as! BottomUpTableCell

		// assign indexPath selected cell
		cell.indexPath = indexPath

		// execute completion closure
		self.selectCell(cell)

		// dismissView and deselectRow
		self.dismissView()
		tableView.deselectRow(at: indexPath, animated: false)
	}
}
```

#### BottomUpTableCell.swift

```
import UIKit

@available(iOS 10.0, *)
public class BottomUpTableCell: UITableViewCell {
	// MARK: - Global Static Constants
	static let identifierForTableViewCell: String = "BottomUpTableCell"

	// MARK: - Global Variables
	public var titleLabel: UILabel = UILabel.init()
	public var indexPath: IndexPath = IndexPath.init(row: 0, section: 0)

	// MARK: - Life Cycle
	override public func awakeFromNib() {
		super.awakeFromNib()
	}

	override public func setSelected(_ selected: Bool, animated: Bool) {
		super.setSelected(selected, animated: animated)
	}

	required init?(coder aDecoder: NSCoder) {
		super.init(coder: aDecoder)
	}

	override init(style: UITableViewCell.CellStyle, reuseIdentifier: String?) {
		super.init(style: style, reuseIdentifier: reuseIdentifier)

		// setup view
		self.titleLabel.font = UIFont.systemFont(ofSize: 16)
		self.titleLabel.textColor = UIColor(red: 100 / 255, green: 100 / 255, blue: 100 / 255, alpha: 1.0)
		self.contentView.addSubview(self.titleLabel)

		// use autolayout
		self.titleLabel.translatesAutoresizingMaskIntoConstraints = false
		self.titleLabel.centerYAnchor.constraint(equalTo: self.contentView.centerYAnchor).isActive = true
		self.titleLabel.leadingAnchor.constraint(equalTo: self.contentView.leadingAnchor, constant: 16).isActive = true
	}
}
```

#### BottomSheet.swift

```
import UIKit

@available(iOS 10.0, *)
public class YYBottomSheet {
	// MARK: - Enumerations
	public enum Components {
		case bottomUpTable
		case simpleToast
	}

	public enum BottomUpTableOptions {
		case allowTouchOutsideToDismiss
		case backgroundAlpha
		case tableViewHeight
		case tableRowHeight
		case tableViewCellLabelTextColor
		case tableViewSeperatorStyle
		case headerViewBackgroundColor
		case headerViewTitleLabelTextColor
	}

	public enum SimpleToastOptions {
		case showDuration
		case backgroundColor
		case beginningAlpha
		case messageFont
		case messageColor
	}

	// MARK: - Component Varialbes
	public var componentType: Components
	public var bottomUpTable: BottomUpTable!
	public var simpleToast: SimpleToast!

	// MARK: - Initializations
	public init(bottomUpTableTitle title: String, dataArray: Array<String>?, options: Dictionary<YYBottomSheet.BottomUpTableOptions, Any>?, completion selectHandler: BottomUpTable.SelectHandler?) {
		self.componentType = .bottomUpTable
		self.bottomUpTable = BottomUpTable.init(title: title, dataArray: dataArray, completion: selectHandler)

		for option in options ?? [:] {
			switch option.key {
			case .allowTouchOutsideToDismiss:
				if let value = option.value as? Bool {
					self.bottomUpTable.allowTouchOutsideToDismiss = value
				}
			case .backgroundAlpha:
				if let value = option.value as? CGFloat {
					self.bottomUpTable.backgroundAlpha = value
				}
			case .tableViewHeight:
				if let value = option.value as? CGFloat {
					self.bottomUpTable.tableViewHeight = value
				}
			case .tableRowHeight:
				if let value = option.value as? CGFloat {
					self.bottomUpTable.tableRowHeight = value
				}
			case .tableViewCellLabelTextColor:
				if let value = option.value as? UIColor {
					self.bottomUpTable.tableViewCellLabelTextColor = value
				}
			case .tableViewSeperatorStyle:
				if let value = option.value as? UITableViewCell.SeparatorStyle {
					self.bottomUpTable.tableViewSeperatorStyle = value
				}
			case .headerViewBackgroundColor:
				if let value = option.value as? UIColor {
					self.bottomUpTable.headerViewBackgroundColor = value
				}
			case .headerViewTitleLabelTextColor:
				if let value = option.value as? UIColor {
					self.bottomUpTable.headerViewTitleLabelTextColor = value
				}
			}
		}
	}

	public init(simpleToastMessage message: String, options: Dictionary<YYBottomSheet.SimpleToastOptions, Any>?) {
		self.componentType = .simpleToast
		self.simpleToast = SimpleToast.init(message: message)

		for option in options ?? [:] {
			switch option.key {
			case .showDuration:
				if let value = option.value as? Double {
					self.simpleToast.showDuration = value
				}
			case .backgroundColor:
				if let value = option.value as? UIColor {
					self.simpleToast.backColor = value
				}
			case .beginningAlpha:
				if let value = option.value as? CGFloat {
					self.simpleToast.beginningAlpha = value
				}
			case .messageFont:
				if let value = option.value as? UIFont {
					self.simpleToast.messageFont = value
				}
			case .messageColor:
				if let value = option.value as? UIColor {
					self.simpleToast.messageColor = value
				}
			}
		}
	}

	// MARK: - Usage
	public func show() {
		switch self.componentType {
		case .bottomUpTable:
			self.bottomUpTable.show()
		case .simpleToast:
			self.simpleToast.show()
		}
	}
}
```

完整代码：  
https://github.com/DevYeom/YYBottomSheet