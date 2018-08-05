<del>轮播图居然是如此的简单，我之前以为要学到什么程度才能实现呢？</del>

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>

    <script>

        var pos = 0;
        function change() {
            var imgView = document.getElementById('banner_img');
            var imgArr = ['img/img01.png', 'img/img02.png', 'img/img03.png'];


            if (pos >= imgArr.length) {
                pos = 0;
            }
            var path = imgArr[pos % imgArr.length];
            pos++;
            console.log("change path==" + path);
            imgView.src = path;
        }
        var intervalNumber = 0;
        function banner() {
            console.log("window.onload");
            intervalNumber = setInterval("change()", 1000);
        }

        function clearInv() {
            window.clearInterval(intervalNumber);
        }
    </script>
</head>
<body onload="banner()" onunload="clearInv()">

    <hr/>
    <img src="img/img03.png" alt="banner" width="70%" height="70%" id="banner_img">
</body>
</html>
```