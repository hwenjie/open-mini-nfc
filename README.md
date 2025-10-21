# NFC工具小程序

这是一个微信小程序项目，用于NFC标签打开微信小程序时，nfc卡数据读取和写入操作。

> 本项目由AI辅助编写，基本的读写功能是正常的，还有一些小错误没有修改（例：文字提示、信息的显示错误），请根据实际需求进行修改。


# 截图
<img src="images/b.jpg" width="210px">
<img src="images/a.jpg" width="210px">

# 功能介绍

## 功能特性

### 1. NFC标签读取
- 读取NFC标签类型和内容信息
- 显示详细的NDEF记录信息
- 检测标签是否支持打开小程序
- 自动解析URL Scheme
- 支持复制URL Scheme到剪贴板

### 2. NFC标签写入
- 输入微信小程序URL Scheme
- 实时验证URL Scheme格式
- 按照微信官方规范写入NFC标签
- 支持NDEF格式的NFC标签写入
- 写入两条记录：URI记录和Android应用记录

## 技术实现

### NFC数据格式
根据微信官方文档，NFC标签必须包含两条Record：

1. **URI RecordType（记录1）**
   - TNF: `0x01` (Well-Known)
   - Type: `U`
   - Payload: 小程序URL Scheme（首位加0x00）

2. **Android Application Record, AAR（记录2）**
   - TNF: `0x04` (NFC Forum external type)
   - Type: `android.com:pkg`
   - Payload: `com.tencent.mm`

### 核心工具函数

#### str2ab(text, extraBytes)
将字符串转换为ArrayBuffer，支持额外字节前缀。

#### validateUrlScheme(scheme)
验证URL Scheme格式是否正确。

#### createNfcRecords(urlScheme)
创建符合微信规范的NFC记录数据。

#### parseNfcData(nfcData)
解析NFC标签数据，提取标签信息和URL Scheme。

## 使用方法

### 读取NFC标签
1. 打开"读取NFC"页面
2. 点击"开始读取"按钮
3. 将NFC标签贴近手机背面
4. 查看标签信息和URL Scheme

### 写入NFC标签
1. 打开"写入NFC"页面
2. 输入微信小程序URL Scheme
3. 点击"开始写入"按钮
4. 将可写入的NFC标签贴近手机背面
5. 等待写入完成

## 注意事项

1. **设备要求**：需要支持NFC的Android设备
2. **标签格式**：必须使用NDEF格式的NFC标签
3. **写入顺序**：必须先写入URI记录，再写入Android应用记录
4. **URL Scheme格式**：必须是微信小程序的URL Scheme格式
5. **权限设置**：需要在app.json中配置NFC权限

## 项目结构

```
├── app.js                 # 小程序入口文件
├── app.json              # 小程序配置文件
├── app.wxss              # 全局样式文件
├── sitemap.json          # 站点地图配置
├── utils/
│   └── nfc.js            # NFC工具函数
├── pages/
│   ├── nfc-read/         # NFC读取页面
│   │   ├── nfc-read.js
│   │   ├── nfc-read.wxml
│   │   ├── nfc-read.wxss
│   │   └── nfc-read.json
│   └── nfc-write/        # NFC写入页面
│       ├── nfc-write.js
│       ├── nfc-write.wxml
│       ├── nfc-write.wxss
│       └── nfc-write.json
└── images/               # 图标资源目录
```

## 开发说明

### 环境要求
- 微信开发者工具
- 支持NFC的Android设备
- NDEF格式的NFC标签

### 调试建议
1. 在真机上测试NFC功能
2. 确保NFC标签格式正确
3. 检查URL Scheme格式是否符合规范
4. 注意写入顺序和字节格式

## 参考文档

- [微信小程序NFC API文档](https://developers.weixin.qq.com/miniprogram/dev/api/device/nfc/Ndef.writeNdefMessage.html)
- [NFC标签打开小程序实现方案](https://developers.weixin.qq.com/community/develop/article/doc/000a860cf101d8f871207969061413)
