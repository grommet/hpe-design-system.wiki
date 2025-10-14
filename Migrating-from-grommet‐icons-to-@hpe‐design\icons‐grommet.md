HPE Icons are HPE specific icons complimenting HPE's new logo, typeface, and colors introduced in [hpe-design-tokens, v2 - Landmark](https://github.com/grommet/hpe-design-system/releases/tag/hpe-design-tokens%402.0.0).

`@hpe-design/icons-grommet` provides HPE Icons for React applications built with Grommet and target HPE specific use cases.

## Overview

**From:** `grommet-icons`
**To:** `@hpe-design/icons-grommet`

This migration introduces an updated icon library with improved naming consistency, clearer semantics, and refined visual alignment.
Some icons remain unchanged, others are deprecated, and several have been remapped to new names for consistency.

## Contents

* [Key benefits](#key-benefits)
* [Notable differences](#notable-differences)
* [Naming convention](#naming-convention)
* [Migration](#migration)
  * [Change types](#change-types)
  * [Update libraries](#update-libraries)
  * [Update library imports](#update-library-imports)
  * [Update remapped icon names](#update-remapped-icon-names)
* [Codemod](#codemod)
* [Mapping reference](#mapping-reference)
  * [New](#new)
  * [Remapped](#remapped)
  * [Deprecated](#deprecated)
    * [Glyphs](#glyphs)
    * [Logos](#logos)
  * [Unchanged](#unchanged)

## Key benefits

- **Curated, HPE specific icon set** - HPE Icons are a subset of those previously provided in `grommet-icons`. Duplicative, ambiguous, and non-HPE specific icons have been removed. See [icon migration](link to section) for suitable replacements.
- **Improved naming** - Semantically named icons prescribing which icon icon is suited for the use case.
- **Design-to-code parity** - Icon names within Figma and this library have one-to-one parity for design-to-code consistency.
- **Seamless integration** - All icons work seamlessly with `grommet` and `grommet-theme-hpe`.

## Notable differences

Differences between `grommet-icons` and `@hpe-design/icons-grommet` include:

- Namespace remapping
  - Consolidated status icons. 
  - safdasffds
- **Removals**
  - Brand, social, and product badges (e.g. Facebook, Figma, Ubuntu, etc.) [Deprecated badges](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-grommet%E2%80%90icons-to-@hpe%E2%80%90design%5Cicons%E2%80%90grommet#logos)
  - Icon glyphs sans known HPE use cases [Removals](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-grommet%E2%80%90icons-to-@hpe%E2%80%90design%5Cicons%E2%80%90grommet#glyphs)

## Naming convention

Icon naming convention follows `[entity | concept] - [action | context] - [style | variant] - [modifier]`.

## Migration

Note, a [codemod migration assist](#codemod) is available providing automated import replacement and icon name remapping.

### Change types


| Category | Description | Action required |
| -- | -- | -- |
| 🌟 [New](#new) | Icon is a new addition to the set. | No migration steps required. |
| 🔁 [Remapped](#remapped) | Icon name or glyph meaning has changed. | Update import paths and component references according to the mapping table provided. |
| ⚠️ [Deprecated](#deprecated) | Icon is removed with no direct replacement. | Review each use; replace with a suitable semantic or visual alternative. |where appropriate. Request help from the DS team if no candidate is found. |
| ✅ [No change](#unchanged) | Icon name and purpose are identical between libraries. | Repoint library — existing imports will continue to work. |



### Update libraries

Remove `grommet-icons` as a dependency. Install `@hpe-design/icons-grommet`.
```bash
# NPM
npm uninstall grommet-icons
npm install @hpe-design/icons-grommet

# Yarn
yarn remove grommet-icons
yarn add @hpe-design/icons-grommet

# Pnpm
pnpm uninstall grommet icons
pnpm install @hpe-design/icons-grommet

```


### Update library imports

Replace `grommet-icons` with `@hpe-design/icons-grommet` for all imports.
```diff
- import { Alert } from 'grommet-icons';
+ import { Alert } from '@hpe-design/icons-grommet';
```

### Update remapped icon names

Use the mapping reference tables for suitable replacements.
```diff
- import { StatusCriticalSmall } from 'grommet-icons';
+ import { StatusCritical } from `@hpe-design/icons-grommet`;
```

## Codemod

Codemod migration assist: [Script available](https://github.com/grommet/hpe-design-system/tree/master/packages/codemods#migrate-grommet-icons-to-hpe) providing automated import replacements and icon name remapping.

## Mapping reference

### New
🌟
Legacy name | New name 
-- | -- 
-- | AIGen 
-- | AIGenFill 
-- | AISystems 
-- | App 
-- | Battery
-- | BatteryEmpty
-- | BatteryFull
-- | BatteryLow
-- | Bulb
-- | CaretLeft 
-- | ChartBar 
-- | ChartLine 
-- | ChartPie 
-- | ChatConversation 
-- | CaretRight 
-- | CircleEmpty 
-- | CircleFill
-- | CloudAdd
-- | CloudLocked 
-- | CloudOffline
-- | Dial
-- | DocumentWarning
-- | EmergencyFill
-- | FiveG
-- | Focus   
-- | FolderAdd 
-- | FolderSearch 
-- | Gpu 
-- | Left 
-- | LinkPrev 
-- | ListOrdered 
-- | ListUnordered 
-- | Lodging   
-- | MapAdd 
-- | Mode 
-- | Meeting 
-- | NetworkSwitch 
-- | Progress
-- | RestroomUnisex
-- | Right
-- | Sensor
-- | SensorLocked
-- | SensorOff
-- | Settings
-- | ShieldCheck
-- | ShieldEmergency
-- | ShieldUnsecure
-- | StarFill
-- | StarHalfFill
-- | TableAddColumn
-- | TableSearch
-- | Temperature
-- | Theme
-- | TreeNode
-- | WifiLocked
-- | WifiOff 


### Remapped
🔁
Legacy name | New name 
-- | -- 
Action | Connect
AddCircle | Add
AidOption | Aid
AppsRounded | Apps
BarChart | ChartBar
Basket | Cart
CaretDownFill | CaretDown
CaretLeftFill | CaretLeft
CaretNext | CaretRight
CaretPrevious | CaretLeft
CaretRightFill | CaretRight
CaretUpFill | CaretUp
CatalogOption | Catalog
ChatOption | ChatConversation
CircleAlert | Alert
CircleInformation | Info
CirclePlay | Play
CircleQuestion | Help
ClearOption | Erase
Cli | Console
ContactInfo | Contact
ContextualHelp | Help
DisabledOutline | StatusDisabled
DownloadOption | Download
Drawer | Inbox
EmptyCircle | CircleEmpty
FanOption | Fan
FlagFill | Flag
FormAdd | Add
FormAttachment | Attachment
FormCalendar | Calendar
FormCheckmark | Checkmark
FormClock | Clock
FormClose | Close
FormCut | Cut
FormDown | Down
FormEdit | Edit
FormFilter | Filter
FormFolder | Folder
FormLocation | Location
FormLock | Lock
FormNext | Right
FormNextLink | LinkNext
FormPin | Pin
FormPrevious | Left
FormPreviousLink | LinkPrev
FormRefresh | Refresh
FormSchedule | Calendar
FormSearch | Search
FormSubtract | Subtract
FormTrash | Trash
FormUp | Up
FormUpload | Upload
FormView | View
FormViewHide | Hide
GenAI | AIGen
GenAIFill | AIGenFill
HelpOption | Help
HomeOption | Home
HomeRounded | Home
Indicator | Location
InstallOption | Install
Launch | Deploy
License | Certificate
LineChart | ChartLine
LinkDown | LinkBottom
LinkPrevious | LinkPrev
LinkUp | LinkTop
MailOption | Mail
MapLocation | Map
Next | Right  
OrderedList | ListOrdered
PieChart | ChartPie
Plan | Calendar
Plug | Connect
PowerShutdown | Power
Previous | Left
Radial | CircleEmpty
RadialSelected | CircleFill
Schedule | Calendar
SettingsOption | Settings 
ShareOption | Share
ShareRounded | Share
Star | StarFill
StarOutline | Star
StatusCriticalSmall | StatusCritical
StatusDisabledSmall | StatusDisabled
StatusGoodSmall | StatusGood
StatusInfoSmall | StatusInfo
StatusUnknownSmall | StatusUnknown
StatusWarningSmall | StatusWarning
StepsOption | Steps
SubtractCircle | Subtract
TapeOption | Tape
Tasks | Progress
Terminal | Console
Tip | ToolTip
Tree | TreeNode
TreeOption | Tree
Troubleshoot | Tools
UnorderedList | ListUnordered
UploadOption | Upload
VolumeControl | Dial



### Deprecated

#### Glyphs
⚠️ 

Legacy name | New name 
-- | -- 
BlockQuote | --
Bold | --
BottomCorner | --
Capacity | --
Centos | --
Checkbox | --
CheckboxSelected | --
Css3 | --
Emoji | --
Fireball | --
Gremlin | --
Html5 | --
Italic | --
Java | --
Js | --
Monospace | --
Sort | --
ScheduleNew | --
SchedulePlay | --
Schedules | --
StatusPlaceholder | --
StatusPlaceholderSmall | --
StrikeThrough | --
Stripe | --
Subscript | --
Superscript | --
TextAlignCenter | --
TextAlignFull | --
TextAlignLeft | --
TextAlignRight | --
Toast | --
TopCorner | --
Underline | --

#### Logos

⚠️
 
Legacy name | New name 
-- | -- 
AdobeCreativeCloud | --
Amazon | --
Amex | --
Android | --
Apple | --
AppleAppStore | --
AppleMusic | --
ApplePodcasts | --
Archlinux | --
Aruba | --
Bitcoin | --
Chrome | --
Cloudlinux | --
Codepen | --
CodeSandbox | --
CreativeCommons | --
Debian | --
Docker | --
Dos | --
Dribbble | --
Dropbox | --
Dxc | --
Ebay | --
Edge | --
Ezmeral | --
Facebook | --
FacebookOption | --
Fedora | --
Figma | --
Firefox | --
Freebsd | --
Gatsbyjs | --
Github | --
Golang | --
Google | --
GooglePay | --
GooglePlay | --
GooglePlus | --
GoogleWallet | --
GraphQl | --
Grommet | --
Hadoop | --
Heroku | --
Horton | --
Hp | --
Hpe | --
HpeLabs | --
Hpi | --
Instagram | --
InternetExplorer | --
Kubernetes | --
Lastfm | --
Linkedin | --
LinkedinOption | --
Mandriva | --
Mastercard | --
Medium | --
Meta | --
Microfocus | --
Mysql | --
Node | --
Norton | --
Npm | --
Onedrive | --
Opera | --
Oracle | --
Paypal | --
Skype | --
Slack | --
Snapchat | --
Solaris | --
Soundcloud | --
Spectrum | --
Spotify | --
Square | --
StackOverflow | --
PiedPiper | --
Pinterest | --
Pocket | --
ProductHunt | --
Raspberry | --
Reactjs | --
Reddit | --
Redhat | --
SafariOption | --
SamsungPay | --
Sco | --
Suse | --
Swift | --
Threads | --
Tiktok | --
Tumblr | --
Turbolinux | --
Twitch | --
Twitter | --
Ubuntu | --
Venmo | --
Vimeo | --
Visa | --
Vmware | --
WeChat | --
WhatsApp | --
Windows | --
WindowsLegacy | --
Wordpress | --
X | --
Xing | --
Youtube | --
Zoom | --



### Unchanged

✅ 
Legacy name | New name 
-- | -- 
Accessibility | Accessibility 
Achievement | Achievement 
Actions | Actions 
Ad | Ad 
Add | Add 
Aed | Aed 
Aggregate | Aggregate 
Aid | Aid 
Alarm | Alarm 
Alert | Alert 
Analytics | Analytics 
Anchor | Anchor 
Announce | Announce 
Apps | Apps 
Archive | Archive 
Article | Article 
Ascend | Ascend 
Ascending | Ascending 
AssistListening | AssistListening 
Atm | Atm 
Attachment | Attachment 
Attraction | Attraction 
Baby | Baby 
BackTen | BackTen 
Bar | Bar 
Beacon | Beacon 
Bike | Bike 
BladesHorizontal | BladesHorizontal 
BladesVertical | BladesVertical 
Blog | Blog 
Bluetooth | Bluetooth 
Book | Book 
Bookmark | Bookmark 
Braille | Braille 
Briefcase | Briefcase 
Brush | Brush 
Bucket | Bucket 
Bug | Bug 
Bundle | Bundle 
Bus | Bus 
BusinessService | BusinessService 
Cafeteria | Cafeteria 
Calculator | Calculator 
Calendar | Calendar 
Camera | Camera 
Car | Car 
CaretDown | CaretDown 
CaretUp | CaretUp 
Cart | Cart 
Catalog | Catalog 
Certificate | Certificate 
Channel | Channel 
ChapterAdd | ChapterAdd 
ChapterNext | ChapterNext 
ChapterPrevious | ChapterPrevious 
Chat | Chat 
Checkmark | Checkmark 
Clear | Clear 
Clipboard | Clipboard 
Clock | Clock 
Clone | Clone 
Close | Close 
ClosedCaption | ClosedCaption 
Cloud | Cloud 
CloudComputer | CloudComputer 
CloudDownload | CloudDownload 
CloudSoftware | CloudSoftware 
CloudUpload | CloudUpload 
Cluster | Cluster 
CoatCheck | CoatCheck 
Code | Code 
Coffee | Coffee 
Columns | Columns 
Command | Command 
Compare | Compare 
Compass | Compass 
Compliance | Compliance 
Configure | Configure 
Connect | Connect 
Connectivity | Connectivity 
Console | Console 
Contact | Contact 
Contract | Contract 
Copy | Copy 
Cpu | Cpu 
CreditCard | CreditCard 
Cube | Cube 
Cubes | Cubes 
Currency | Currency 
Cursor | Cursor 
Cut | Cut 
Cycle | Cycle 
Dashboard | Dashboard 
Database | Database 
Deliver | Deliver 
Deploy | Deploy 
Descend | Descend 
Descending | Descending 
Desktop | Desktop 
Detach | Detach 
Device | Device 
Diamond | Diamond 
Directions | Directions 
Disc | Disc 
Dislike | Dislike 
DislikeFill | DislikeFill 
Document | Document 
DocumentCloud | DocumentCloud 
DocumentConfig | DocumentConfig 
DocumentCsv | DocumentCsv 
DocumentDownload | DocumentDownload 
DocumentExcel | DocumentExcel 
DocumentImage | DocumentImage 
DocumentLocked | DocumentLocked 
DocumentMissing | DocumentMissing 
DocumentNotes | DocumentNotes 
DocumentOutlook | DocumentOutlook 
DocumentPdf | DocumentPdf 
DocumentPerformance | DocumentPerformance 
DocumentPpt | DocumentPpt 
DocumentRtf | DocumentRtf 
DocumentSound | DocumentSound 
DocumentStore | DocumentStore 
DocumentTest | DocumentTest 
DocumentText | DocumentText 
DocumentThreat | DocumentThreat 
DocumentTime | DocumentTime 
DocumentTransfer | DocumentTransfer 
DocumentTxt | DocumentTxt 
DocumentUpdate | DocumentUpdate 
DocumentUpload | DocumentUpload 
DocumentUser | DocumentUser 
DocumentVerified | DocumentVerified 
DocumentVideo | DocumentVideo 
DocumentWindows | DocumentWindows 
DocumentWord | DocumentWord 
DocumentZip | DocumentZip 
Domain | Domain 
Down | Down 
Download | Download 
Drag | Drag 
DriveCage | DriveCage 
Duplicate | Duplicate 
Edit | Edit 
Eject | Eject 
Elevator | Elevator 
Emergency | Emergency 
Erase | Erase 
Escalator | Escalator 
Expand | Expand 
Fan | Fan 
FastForward | FastForward 
Favorite | Favorite 
Filter | Filter 
FingerPrint | FingerPrint 
Firewall | Firewall 
Flag | Flag 
Flows | Flows 
Folder | Folder 
FolderCycle | FolderCycle 
FolderOpen | FolderOpen 
ForwardTen | ForwardTen 
Gallery | Gallery 
Gamepad | Gamepad 
Gateway | Gateway 
Gem | Gem 
Gift | Gift 
Globe | Globe 
Grid | Grid 
Group | Group 
Grow | Grow 
Halt | Halt 
Help | Help 
HelpBook | HelpBook 
Hide | Hide 
History | History 
Home | Home 
Host | Host 
HostMaintenance | HostMaintenance 
IceCream | IceCream 
Image | Image 
Impact | Impact 
Inbox | Inbox 
Info | Info 
Inherit | Inherit 
InProgress | InProgress 
Insecure | Insecure 
Inspect | Inspect 
Install | Install 
Integration | Integration 
Iteration | Iteration 
Key | Key 
Keyboard | Keyboard 
Language | Language 
Layer | Layer 
Like | Like 
LikeFill | LikeFill 
Link | Link 
LinkBottom | LinkBottom 
LinkNext | LinkNext 
LinkTop | LinkTop 
List | List 
Local | Local 
Location | Location 
LocationPin | LocationPin 
Lock | Lock 
Login | Login 
Logout | Logout 
Lounge | Lounge 
Magic | Magic 
Mail | Mail 
Manual | Manual 
Map | Map 
Memory | Memory 
Menu | Menu 
Microphone | Microphone  
Money | Money 
Monitor | Monitor 
Moon | Moon 
More | More 
MoreVertical | MoreVertical  
Mouse | Mouse 
Multimedia | Multimedia 
Multiple | Multiple 
Music | Music 
Navigate | Navigate 
Network | Network 
NetworkDrive | NetworkDrive 
New | New 
NewWindow | NewWindow 
Nodes | Nodes 
Note | Note 
Notes | Notes 
Notification | Notification  
ObjectGroup | ObjectGroup 
ObjectUngroup | ObjectUngroup 
OfflineStorage | OfflineStorage 
Optimize | Optimize 
Organization | Organization 
Overview | Overview 
Package | Package 
Paint | Paint 
Pan | Pan 
Pause | Pause 
PauseFill | PauseFill 
Performance | Performance 
PersonalComputer | PersonalComputer 
Phone | Phone 
PhoneFlip | PhoneFlip 
PhoneHorizontal | PhoneHorizontal 
PhoneVertical | PhoneVertical 
Pin | Pin 
Play | Play 
PlayFill | PlayFill 
Power | Power 
PowerCycle | PowerCycle 
PowerForceShutdown | PowerForceShutdown 
PowerReset | PowerReset 
Print | Print 
Projects | Projects 
Qr | Qr 
Redo | Redo 
Refresh | Refresh 
Resources | Resources 
Restaurant | Restaurant 
Restroom | Restroom 
RestroomMen | RestroomMen 
RestroomWomen | RestroomWomen 
Resume | Resume 
Return | Return 
Revert | Revert 
Rewind | Rewind 
Risk | Risk 
Robot | Robot 
RotateLeft | RotateLeft 
RotateRight | RotateRight 
Rss | Rss 
Run | Run 
Sans | Sans 
Satellite | Satellite 
Save | Save 
Scan | Scan 
Scorecard | Scorecard 
Script | Script 
Sd | SD 
Search | Search 
SearchAdvanced | SearchAdvanced 
Secure | Secure   
Select | Select   
Selection | Selection 
Semantics | Semantics 
Send | Send 
Server | Server 
ServerCluster | ServerCluster 
Servers | Servers 
ServicePlay | ServicePlay 
Services | Services 
Share | Share 
Shield | Shield 
ShieldSecurity | ShieldSecurity 
Shift | Shift 
Shop | Shop 
Sidebar | Sidebar 
Sign | Sign 
Spa | Spa 
Split | Split 
Splits | Splits 
Stakeholder | Stakeholder 
StarHalf | StarHalf 
StatusCritical | StatusCritical 
StatusDisabled | StatusDisabled 
StatusGood | StatusGood 
StatusInfo | StatusInfo 
StatusUnknown | StatusUnknown 
StatusWarning | StatusWarning 
Steps | Steps 
Stop | Stop 
StopFill | StopFill 
Storage | Storage 
StreetView | StreetView 
Subtract | Subtract 
Sun | Sun 
Support | Support 
Swim | Swim 
Switch | Switch 
Sync | Sync 
System | System 
Table | Table 
TableAdd | TableAdd 
Tag | Tag 
Tape | Tape 
Target | Target 
Task | Task 
Technology | Technology 
Template | Template 
Test | Test 
TestDesktop | TestDesktop 
TextWrap | TextWrap 
Threats | Threats 
ThreeD | ThreeD 
ThreeDffects | ThreeDffects 
Ticket | Ticket  
Time | Time 
Tools | Tools 
Tooltip | Tooltip 
Train | Train 
Transaction | Transaction 
Trash | Trash 
Trigger | Trigger 
Trophy | Trophy 
Tty | Tty 
Undo | Undo 
Unlink | Unlink 
Unlock | Unlock 
Unsorted | Unsorted 
Up | Up 
Update | Update 
Upgrade | Upgrade 
Upload | Upload 
UsbKey | UsbKey 
User | User 
UserAdd | UserAdd 
UserAdmin | UserAdmin 
UserExpert | UserExpert 
UserFemale | UserFemale   
UserManager | UserManager   
UserNew | UserNew 
UserPolice | UserPolice 
UserSettings | UserSettings 
UserWorker | UserWorker 
Validate | Validate 
Vend | Vend 
Video | Video 
View | View 
VirtualMachine | VirtualMachine 
VirtualStorage | VirtualStorage 
VmMaintenance | VMMaintenance 
Volume | Volume 
VolumeLow | VolumeLow 
VolumeMute | VolumeMute 
Vulnerability | Vulnerability 
Waypoint | Waypoint 
Webcam | Webcam 
Wheelchair | Wheelchair 
WheelchairActive | WheelchairActive 
Wifi | Wifi 
WifiLow | WifiLow 
WifiMedium | WifiMedium 
WifiNone | WifiNone 
Workshop | Workshop 
Yoga | Yoga 
ZoomIn | ZoomIn 
ZoomOut | ZoomOut 





