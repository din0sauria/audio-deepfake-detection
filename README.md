# 基于鸿蒙的音频深度伪造检测应用

基于鸿蒙的音频深度伪造检测应用（前端），使用deveco studio ，采用arkTS开发。

### 项目结构解析

项目采用标准的 HarmonyOS 应用结构，核心代码位于 `src/main/ets` 目录下：  

1. **Audio 目录**：包含音频核心功能模块（如播放、录制、数据库操作等组件）。  
2. **commons/comp**：存放公共组件。  
3. **entryability**：应用入口能力，如 `EntryAbility.ets` 定义应用启动逻辑。  
4. **pages**：页面组件，`Index.ets` 为主页，`recordIndex.ets` 为录音页。  
5. **utils**：工具类，如权限管理 (`Permission.ets`) 和窗口管理 (`WindowManager.ets`)。  
6. **resources**：存放资源文件（如图片、配置文件 `module.json5`）。  

---

### 核心功能实现思路-`Index.ets`

代码实现了一个 **音频伪造检测** 功能，核心流程如下：  

#### 1. **界面设计**

- **状态管理**：  
  - `@State percent`：动态显示伪造概率百分比。  
  - `@State loading`：控制上传按钮的禁用状态和文本显示。  
  - `@State name`：显示用户选择的文件名。  
- **UI 组件**：  
  - 通过 `Text` 组件动态显示百分比和文件名，颜色根据概率值切换（红/绿）。  
  - 通过 `Button` 组件实现文件上传和页面跳转功能。  

#### 2. **文件选择与上传**

- **文件选择**：  
  - 使用 `picker.DocumentViewPicker` 创建文件选择器，限制用户选择 `.wav`/`.mp3`/`.m4a` 格式的音频文件。  
  - 通过 `authMode: true` 请求用户授权访问文件。  
- **文件处理**：  
  - 将选中的文件复制到应用缓存目录（`context.cacheDir`），避免直接操作原始文件导致的权限问题。  
  - 使用 `fs.copyFileSync` 实现文件拷贝，生成带时间戳的新文件名。  

#### 3. **HTTP 请求与伪造检测**

- **网络通信**：  
  - 使用 `rcp` 模块创建 `Session`，通过 `multipart/form-data` 格式上传文件。  
  - 调用 `session.post` 发送 POST 请求到服务器 `http://110.41.61.229:3006/common/upload`。  
- **响应处理**：  
  - 解析服务器返回的 JSON 数据，提取 `probability` 字段计算伪造概率百分比。  
  - 通过 `promptAction.showToast` 显示服务器返回的提示信息（成功/失败）。  

#### 4. **页面跳转**

- 通过 `router.pushUrl` 跳转到录音页面 (`pages/recordIndex`)，使用 `Single` 模式确保页面栈唯一。  

---

### 关键代码片段说明

```typescript
// 文件选择与上传逻辑  
const documentViewPicker = new picker.DocumentViewPicker(context);  
documentSelectOptions.fileSuffixFilters = ['.wav','.mp3','m4a'];  
await documentViewPicker.select(documentSelectOptions).then((result: string[]) => {  
  // 文件拷贝到缓存目录  
  fs.copyFileSync(file.fd, copyFilePath);  
  // 构造 FormData 并发送请求  
  session.post('http://110.41.61.229:3006/common/upload', formData)  
    .then(response => {  
      this.percent = Number((parseFloat(a.probability)*100).toFixed(2));  
    });  
});  
```

---

### 总结

该功能通过 **文件选择 → 本地缓存 → HTTP 上传 → 结果解析** 的流程实现音频伪造检测，结合状态驱动 UI 更新，并提供了友好的用户交互提示。代码中需注意文件权限管理和网络请求的异常处理，确保应用稳定性和安全性。
