## 使用方法

### flutter_infra_release

获取最新稳定版 Flutter SDK 安装包可从镜像站下载：

```{ztmpl}
{{endpoint}}/flutter_infra_release/releases/stable/
```

Flutter 开发依赖于 [SDK 的升级](https://docs.flutter.cn/install/upgrade/) 和 [Dart Package 生态](https://pub-web.flutter-io.cn/)，因此，如果您的网络访问 Google 受阻，需要将开发设备的如下两个环境变量设置指向镜像站：

- `FLUTTER_STORAGE_BASE_URL`
- `PUB_HOSTED_URL`

以 Linux / macOS 为例，临时设定方式如下：

```{ztmpl lang="bash"}
export FLUTTER_STORAGE_BASE_URL="{{endpoint}}"
```

若希望长期使用镜像，可将其写入 shell 配置文件（bash 写入 `~/.bashrc`，zsh 写入 `~/.zshrc`）：

```{ztmpl lang="bash"}
# bash
echo 'export FLUTTER_STORAGE_BASE_URL="{{endpoint}}"' >> ~/.bashrc

# zsh
echo 'export FLUTTER_STORAGE_BASE_URL="{{endpoint}}"' >> ~/.zshrc
```

在 Windows PowerShell 中，可按如下方式临时设定（如需长期生效，请在系统环境变量中设置）：

```{ztmpl lang="powershell"}
$env:FLUTTER_STORAGE_BASE_URL="{{endpoint}}"
```

`PUB_HOSTED_URL` 部分可以参考 [Dart Pub 帮助](../dart-pub/)。

### download.flutter.io

在编译 Android 项目时，Flutter 还会从 `https://storage.googleapis.com/download.flutter.io` 下载 Java 程序库。新版 Flutter Gradle Plugin 在检测到 `FLUTTER_STORAGE_BASE_URL` 后会自动使用镜像源；如需手动配置，可在 Android 项目目录下的 `build.gradle` 中添加镜像源：

```{ztmpl lang="gradle"}
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url '{{endpoint}}/download.flutter.io' }
    }
}
```

### Flutter SDK

Flutter SDK 的更新会从 GitHub 获取，如您的开发设备访问 GitHub 速度慢，可以参考 [Flutter SDK 镜像](../flutter-sdk.git/)。
