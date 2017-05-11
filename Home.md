最近阅读webrtc，将webrtc安装，编译过程中的一些难点分享如下：

1、下载webrtc的源代码，国内webrtc的代码是被墙的，可以通过ShadowsocksX-NG通过VPN来获取代码，ShadowsocksX是一个游览器的代理，iterm等终端不能通过ShadowsocksX上网，需要安装Proxifier.app,并设置使用本地回环，通过ShadowsocksX-NG上网。
2、下载后整个的工程文件在12G左右，加上编译等，估计需要准备20G。
3、在mac下我基本没有碰到之前rational rose级别的好的分析和整理代码的工具，同事介绍doxygen + http://www.graphviz.org/可以生成整个类图和调用关系和被调用关系图。
4、在mac下，碰到的第一个问题是在执行gn gen out/Default --args='is_debug=true'时，会出现 miss /Library/Developer/CommandLineTools/Platforms/MacOSX.platform/Developer/SDKs 文件夹的错误，新的xcode已经将这个文件夹移动到/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs，所以需要构建一个连接
      a、sudo mkdir -p ./Platforms/MacOSX.platform/Developer/
      b、sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs /Library/Developer/CommandLineTools/Platforms/MacOSX.platform/Developer/SDKs。

5、下一步会出现找不到'xcodebuild'，需要通过如下指令完成sudo xcode-select -s /Applications/Xcode.app/Contents/Developer。
