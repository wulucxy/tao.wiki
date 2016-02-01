# validator
小巧优雅的表单验证插件

## 基本信息
 + 稳定版本：1.0.0
 + 当前维护者：@青铜
 + 依赖模块：
   	+ jquery: ^1.11

## 使用说明
## api

> 插件提供对外接口列表

```bash
identifie: '[required]',                       // 需要校验的表单项，（默认是 `[required]`）
klass: 'error',                                // 校验不通过时错误时添加的 class 名（默认是 `error`）
errorElement: ".row",                          // 错误出现时添加 klass 的元素
autoDisabled : false,                          // 是否默认进来就给btn添加disabled类
onSubmitActive : false,                        // 用户输入实时影响submit btn的状态，默认为false                         
focusinCallback : null,                        // focusin回调方法
keyUpCallback : function(iput){                // input鼠标抬起调用事件        
	return false;
},
errorCallback: function(unvalidFields){        // 出错时的 callback，第一个参数是出错的表单项集合
	return false;
},
successCallback : function(){                  // 校验通过的回调方法
	return false;
}

```