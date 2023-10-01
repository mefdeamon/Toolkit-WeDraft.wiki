**First Draft**是面向 Windows Presentation Foundation (WPF)的一套自定义样式库，包含基础控件的样式以及部分自定义控件的样式。

***

## 控件概览




## 引入项目

### 项目加载
#### 方式1：NuGet包引用

1. 选择“**项目**”>“**管理 NuGet 包**” 。
2. 在“**NuGet 包管理器**”窗口中，选择“**nuget.org**”作为包源。
3. 在 **“浏览** ”选项卡中，搜索 *WeDraft.Toolkit.FirstDraft*，在列表中选择 **WeDraft.Toolkit.FirstDraft** ，然后选择“ **安装**”。

#### 方式2：Github源代码添加

1. 打开**github**，搜索**![Owner avatar](https://avatars.githubusercontent.com/u/46558964?s=32&v=4)**[[Toolkit-WeDraft](https://github.com/mefdeamon/Toolkit-WeDraft)](https://github.com/mefdeamon/Toolkit-WeDraft)
2. 下载源代码或者Clone到本地（如果安装了git）
3. 解压并打开源代码，找到**FirstDraft**，直接拷贝到目标项目同级目录下
4. 选择“**解决方案**”>“**添加**”>“**现有项**”，找到刚刚拷贝的FirstDraft文件夹，选择 **FirstDraft.csproj**文件。
5. 打开“**项目**（自己创建的项目）”，找到“**依赖项**” 。
6. 右键打开，选择“**添加项目引用**”，并找到**FirstDraft**，点击确定。

### 资源加载

打开App.xaml文件，并在添加以下内容

```xaml
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="pack://application:,,,/FirstDraft;component/Themes/Ui.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
```

完整代码

```xaml
<Application x:Class="FirstDraft.ApplyDemo.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:FirstDraft.ApplyDemo"
             xmlns:data="clr-namespace:FirstDraft.ApplyDemo.Data"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/FirstDraft;component/Themes/Ui.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```



## 控件使用

## 说明文档



