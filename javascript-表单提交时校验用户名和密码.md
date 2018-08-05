```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>

    <script>
        function checkInput() {
            var username = document.getElementById('username_text').value;
            var password = document.getElementById('password_text').value;

            console.log(username + " : " + password);
            alert(username + " : " + password);
            // todo: 执行用户名校验
        }
    </script>
</head>
<body>

<form method="post" onsubmit="return checkInput()">

    <input type="text" placeholder="请输入用户名" id="username_text">
    <br/>
    <input type="text" placeholder="password" id="password_text">

    <input type="submit" value="提交">
</form>
</body>
</html>
```

注意：`onsubmit="return checkInput()"` 这里是用`return funcName()`的方式的。