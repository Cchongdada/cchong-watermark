# Cchong Photo Studio

面向数码照片和胶片扫描件的水印与方向调整工具，提供自托管网页端及 Android 离线端。可以批量添加 RGB 直方图、拍摄参数和署名，也能手动填写胶卷与相机信息，为照片生成统一风格的输出。

网页端使用 Python、FastAPI 与 Pillow，视频处理依赖 FFmpeg；Android 端使用 Java、Media3 与 ONNX Runtime。自动转正集成现成方向识别模型，不是本项目自行训练的模型。

## 能做什么

- 每批最多 100 张；支持整批设置与单张独立调整。
- 调整水印大小、位置、黑白/自动颜色，预览并对比原图。
- 读取 ISO、快门、光圈等 EXIF 信息，绘制 RGB 直方图；参数不足时可能补充经纬度或像素尺寸，分享前请检查输出。
- 胶片模式支持品牌/型号搜索、手动填写相机与胶卷；目录资料见 [胶卷目录说明](docs/film-catalog.md)。
- 左转、右转、还原方向及自动转正。
- 网页批量处理显示逐张结果并支持失败重试；Android 前台服务支持通知栏查看进度。

## 选择使用方式

### 网页端：在自己的服务器或 NAS 运行

需要 Docker 和 Docker Compose。在项目根目录执行：

```sh
docker compose up -d --build
```

Dockerfile 当前通过镜像站获取 Python 基础镜像，构建失败时请检查该镜像站及软件包源是否可达。

打开 `http://服务器或NAS地址:8088/`。选择照片 → 设置水印/胶片信息和方向 → 检查预览 → 生成并下载。更新源码后再次执行同一构建命令；查看日志用 `docker compose logs --tail=100 watermark`，停止服务用 `docker compose down`。

默认 Compose 设置的上传限制为 256 MB，映射 8088 到容器 8080。服务没有登录认证，适合可信局域网；对外访问应在前置网关配置认证及 HTTPS。PWA 安装也通常需要 HTTPS。

处理在自托管服务器完成，不会发送到项目作者的服务器。结果写入容器临时目录并约一小时后清理；原图不作为持久文件保留。照片需上传到你所部署的服务器，处理动态照片时保持网页开启。

### Android：手机本地离线处理

源项目最低 Android 10（API 29），运行时不申请网络权限。可从相册、系统文件选择器或文件夹导入照片，处理结果写入系统相册的 `Pictures/Cchong`。

文件夹导入仅扫描当前层，跳过不支持格式及重复 URI，不递归读取子目录。超过 50 张会提示确认，每批仍最多 100 张。切后台或锁屏可由前台服务继续处理；强制停止、撤销文件权限或关机仍会中断任务。

**安装包与源码版本不同步：**仓库当前能直接找到的 APK 是 [CchongWatermark-offline-1.4.apk](CchongWatermark-offline-1.4.apk)，而源码 Gradle 配置的版本为 1.13。不要假定此 APK 已包含当前源码的全部功能；本仓库尚无 GitHub Release 可供选择新版 APK。

## 格式与兼容范围

- 网页静态照片支持 JPG、PNG、WebP、HEIC/HEIF、AVIF，静态输出为 JPEG。
- 网页实现了 Android Motion Photo 1.0 相关的 JPEG、HEIC、AVIF 静帧与附带视频处理；不是对所有厂商变体的兼容保证。
- Android 静态格式取决于系统解码能力；动态处理主要为 JPEG Motion Photo，动态 HEIC/AVIF 尚未实现。
- 动态照片的视频会重新处理并封装；小米相册等对第三方输出的识别仍需实机确认。
- 不支持将 iOS Live Photo 直接导回系统相册作为原生实况照片。

请先用少量副本测试自己的设备格式；保留原件，检查动态内容与拍摄参数后再批量处理。

## 自动转正

使用 Duarte Barbosa 的自然照片方向模型。网页在自托管服务器推理，Android 在本地离线推理。当前逻辑仅在模型分数达到 0.90 时自动应用，不确定时保留方向，仍可手动修正。

该分数不是准确率保证，倒影、俯拍、抽象画面等应人工检查。模型约 80.6 MB；Android 首次使用需复制模型到私有目录。来源及许可见 [模型说明](app/models/README.txt) 与 [模型许可证](app/models/LICENSE-orientation.txt)。

## 开发与检查

- `app/main.py`：FastAPI 接口、图片及动态照片处理。
- `app/static/`：网页界面。
- `app/orientation.py`、`app/models/`：方向识别及模型。
- `android/`：Android 应用。
- `tests/`、`android/tests/`：已有检查。
- `requirements.txt`、`Dockerfile`、`compose.yaml`：网页依赖和部署。

本地网页开发建议使用 Python 3.12 虚拟环境，安装 `requirements.txt`，并确保 FFmpeg 可执行：

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080
python -m pip install httpx
python -m unittest discover -s tests
```

已有方向验证记录见 [verification-1.11.md](tests/verification-1.11.md)，本次文档更新未重新验证设备兼容性。

Android 项目使用 Java 17、compileSdk 36 / Build Tools 36.0.0。仓库没有 Gradle Wrapper；构建需自行准备兼容 Gradle 与 Android SDK。调试构建可在 Android 工程目录执行 `gradle assembleDebug`。发布签名文件不在仓库内：自行分发应使用自己的密钥；无法用自己的密钥覆盖安装作者签名版本。

## 许可与反馈

字体许可证位于 `app/fonts/` 与 Android 字体目录，模型及 ONNX Runtime 许可位于 `app/models/`。仓库未提供覆盖全部自编代码的统一 LICENSE，第三方组件保留各自许可；再分发前请逐项确认。

反馈时请说明网页/Android、源码或 APK 版本、输入格式及复现步骤。示例照片请使用允许公开且已清理隐私信息的文件。
