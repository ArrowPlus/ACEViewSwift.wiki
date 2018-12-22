```
# Uncomment the next line to define a global platform for your project
platform :osx, '10.13'

target 'Arrow' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for Arrow
  pod 'CocoaReactComponentKit'
  pod 'SnapKit'
  pod 'ACEViewSwift', :git => 'https://github.com/ArrowPlus/ACEViewSwift.git', :tag => 'v2.1.0', :submodules => true
end
```