来自对[jquery-cookie](https://github.com/carhartl/jquery-cookie)插件的二次封装.

区别在于：
+ 通过commonJS规范引入，var cookie = require("cookie");
+ namespace统一挂载在cookie下面，而非jquery插件形式的$.cookie.