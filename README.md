<!-- 引入外部CSS文件 -->
<link rel="stylesheet" href="styles.css">

<!--在<head>后加入如下代码（设置页面过期）-->
<meta http-equiv="cache-control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="pragma" content="no-cache">
<meta http-equiv="expires" content="0">
<!--在</head>前加入如上代码（设置页面过期）-->

<!--在<head>后加入如下代码（使用window.location.replace()替换了history.go(-1)）-->
<SCRIPT language=JavaScript>
function password() {
    var maxAttempts = 3; // 最大尝试次数
    var correctPasswords = ['biang', 'ㄅㄧㄤ', '𰻝', '𰻞',""]; // 支持多个密码
    var attempts = 0; // 当前尝试次数

    while (attempts < maxAttempts) {
        var pass1 = prompt('請輸入 biangbiang 麵的 biang 字。', "\uE039");
        if (!pass1) { // 如果用户取消输入
            alert('您取消了操作，页面将返回上一页');
            window.location.replace("https://zuqiuxiaojiang.github.io/note"); // 替换为上一页的地址
            return; // 提前退出函数
        }
        if (correctPasswords.includes(pass1)) { // 检查密码是否在数组中
            alert('密码正确！');
            return "密码验证通过"; // 返回一个明确的值
        } else {
            attempts++;
            alert('密码错误！您还有 ' + (maxAttempts - attempts) + ' 次机会');
        }
    }
    alert('您已用完所有尝试机会，页面将返回上一页');
    window.location.replace("https://zuqiuxiaojiang.github.io/note"); // 替换为上一页的地址
    return "密码验证失败"; // 返回一个明确的值
}

// 调用函数，但不直接写入文档
password();
</SCRIPT>
<!--在</head>前加入如上代码（使用window.location.replace()替换了history.go(-1)）-->

<h1>
<img src="./国旗-球形.png" alt="图片" class="inline-image" />
<span class="inline-title">笔记</span>
</h1>

## NOTE：

<h3>
<p>
	<a href="https://zuqiuxiaojiang.github.io">首页</a> |
	<a href="https://zuqiuxiaojiang.github.io/-">个人</a> |
	<a href="https://zuqiuxiaojiang.github.io/_">工作</a> |
	<a href="https://zuqiuxiaojiang.github.io/note">NOTE</a>
</p>
</h3>

### 生产消耗报表
###### 从第二版开始，代码部分由AI完成。

#### 第一版（停更）
[金山文档版](https://www.kdocs.cn/l/ce3LllnTIh32) |
[腾讯文档版](https://docs.qq.com/sheet/DTmJ6b1NqenhjaUdo)
```bash
以上两版若用，推荐金山文档版。
```

#### 第二版（停更）
[Obsidian版](https://gitcode.com/zuqiuxiaojiang/note) |
[Obsidian版](https://atomgit.com/zuqiuxiaojiang/note)
```bash
以上两版使用Obsidian插件Dataview（文件夹「旧版」内的文件）或Datacore和Git。
```

#### 第三版（停更）
[前端版](https://gitee.com/zuqiuxiaojiang/note)
```bash
利用前端技术。
```

#### 第四版
[APK版1](https://github.com/zuqiuxiaojiang/apk/releases) |
[APK版2](https://github.com/zuqiuxiaojiang/app/releases)
```bash
既然以上共享的版本无人编辑，更无人查看，那就改为自用的APK版。
```

### 部分📱

|班组|调度|电工|仪表|浸油|92无水、压缩空气|
|-|-|-|-|-|-|
|甲班|665550|666109|666309|642500|666513|
|乙班|638768|666332|625276|676916|613531|
|丙班|666446|🈳|🈳|🈳|677775|
|丁班|639293|666363/622331|663056|636252|622292|