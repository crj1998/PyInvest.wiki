模拟登录东方财富网
===
> 东方财富网是中国访问量最大、影响力最大的财经证券门户网站之一。 东方财富网致力于打造专业、权威、为用户着想的财经媒体。2004年3月上线。多年来，凭借权威、全面、专业、及时的优势，东方财富网持续位居中国财经类网站第一位，并不断扩大与竞争对手之间的差距，巩固优势地位。  

在做股票自动化操作时，需要登录[东方财富网](https://passport2.eastmoney.com/pub/login?backurl=http%3A//www.eastmoney.com/)，并保持登录状态，并且许多模拟操作都要使用到cookies中的参数，所以这里将记录如何模拟登陆。  

# 登录过程

![登录界面](https://s2.loli.net/2022/11/19/8EuzTSPARdp3hDy.png)
https://passport2.eastmoney.com/pub/login?backurl

```
<script type="text/javascript">
    var frameUrl = 'https://exaccount2.eastmoney.com/home/login?request=%7b%22agentPageUrl%22%3a%22__origin__%2fpub%2fLoginAgent%22%2c%22redirectUrl%22%3a%22http%3a%2f%2fquote.eastmoney.com%2fsh516100.html%22%2c%22callBack%22%3a%22LoginCallBack%22%2c%22redirectFunc%22%3a%22PageRedirect%22%2c%22data%22%3a%7b%22domainName%22%3a%22passport2.eastmoney.com%22%2c%22deviceType%22%3a%22Web%22%2c%22productType%22%3a%22UserPassport%22%2c%22version%22%3a%220.0.1%22%7d%7d'.replace('__origin__', encodeURIComponent(window.location.protocol + "//" + window.location.host));
    window.document.getElementById('frame_login').src = frameUrl;
</script>
```
页面会跳转到`frameUrl`, 之后还会重定向到`https://exaccount2.eastmoney.com/home/Login?rc=1417725803`。这个页面里面包含了`__RequestVerificationToken` `hdAccountCaptContextId`等重要信息，这些信息表征了一次验证流程。


### 验证码获取
`ctxid`表明验证上下文id

```javascript
var u = "appid=" + n.config.appid + "|ctxid=" + n.config.captchaContextId + "|a=" + n.config.account + "|p=" + n.config.password + "|r=" + Math.random();
i.a.ajax({
    url: n.config.api_server + "api/captcha/get",
    data: {
        ctxid: n.config.captchaContextId,
        request: a.base64Encode(a.encrypt(u))
    },
    type: "get",
    cache: !1,
    dataType: "jsonp",
    jsonpCallback: "cb",
    success: function(e) {
        ...
    },
    error: function() {
        ...
    }
})
```

### 验证码验证
`type` 三种情况 `init` `word` `click`

![word ](https://s2.loli.net/2022/11/19/6euAwKpgM39DNZs.jpg)  
![click](https://s2.loli.net/2022/11/19/3QICOXenbj9YazD.jpg)  

`u` 验证码结果
`d`可缺省

```javascript
var o = "appid=" + n.appid + "|ctxid=" + n.ctxid + "|type=" + n.type + "|u=" + n.userresponse + "|d=" + n.data + "|a=" + t.config.account + "|p=" + t.config.password + "|t=" + (c.Get("endTime", t.id) - c.Get("startTime", t.id)) + "|r=" + Math.random();
i.a.ajax({
    url: t.config.api_server + "api/captcha/Validate",
    data: {
        ctxid: n.ctxid,
        request: a.base64Encode(a.encrypt(o))
    },
    type: "get",
    cache: !1,
    dataType: "jsonp",
    jsonpCallback: "cb",
    success: function(n) {
        ...
    },
    error: function(n) {
        ...
    }
})
```
### 加密分析
`base64Encode(a.encrypt(o))` 明文`o`经过加密后在经过base64编码。

```javascript
o.encrypt = function(n) {
    var e, t = "e98ae8878c264a7e";
    function r(n) {
        if (/^[\x00-\x7f]*$/.test(n))
            return n;
        for (var e = [], t = n.length, r = 0, i = 0; r < t; ++r,
        ++i) {
            var o = n.charCodeAt(r);
            if (o < 128)
                e[i] = n.charAt(r);
            else if (o < 2048)
                e[i] = String.fromCharCode(192 | o >> 6, 128 | 63 & o);
            else {
                if (!(o < 55296 || o > 57343)) {
                    if (r + 1 < t) {
                        var a = n.charCodeAt(r + 1);
                        if (o < 56320 && 56320 <= a && a <= 57343) {
                            var s = 65536 + ((1023 & o) << 10 | 1023 & a);
                            e[i] = String.fromCharCode(240 | s >> 18 & 63, 128 | s >> 12 & 63, 128 | s >> 6 & 63, 128 | 63 & s),
                            ++r;
                            continue
                        }
                    }
                    throw new Error("Malformed string")
                }
                e[i] = String.fromCharCode(224 | o >> 12, 128 | o >> 6 & 63, 128 | 63 & o)
            }
        }
        return e.join("")
    }
    function i(n) {
        return 4294967295 & n
    }
    function o(n, e, t, r, i, o) {
        return (t >>> 5 ^ e << 2) + (e >>> 3 ^ t << 4) ^ (n ^ e) + (o[3 & r ^ i] ^ t)
    }
    function a(n, e) {
        var t, r = n.length, i = r >> 2;
        0 != (3 & r) && ++i,
        e ? (t = new Array(i + 1))[i] = r : t = new Array(i);
        for (var o = 0; o < r; ++o)
            t[o >> 2] |= n.charCodeAt(o) << ((3 & o) << 3);
        return t
    }
    return null == n || 0 === n.length ? n : (n = r(n),
    t = r(t),
    function(n, e) {
        var t = n.length
          , r = t << 2;
        if (e) {
            var i = n[t - 1];
            if (i < (r -= 4) - 3 || i > r)
                return null;
            r = i
        }
        for (var o = 0; o < t; o++)
            n[o] = String.fromCharCode(255 & n[o], n[o] >>> 8 & 255, n[o] >>> 16 & 255, n[o] >>> 24 & 255);
        var a = n.join("");
        return e ? a.substring(0, r) : a
    }(function(n, e) {
        var t, r, a, s, c, l, d = n.length, u = d - 1;
        for (r = n[u],
        a = 0,
        l = 0 | Math.floor(6 + 52 / d); l > 0; --l) {
            for (s = (a = i(a + 2654435769)) >>> 2 & 3,
            c = 0; c < u; ++c)
                t = n[c + 1],
                r = n[c] = i(n[c] + o(a, t, r, c, s, e));
            t = n[0],
            r = n[u] = i(n[u] + o(a, t, r, u, s, e))
        }
        return n
    }(a(n, !0), ((e = a(t, !1)).length < 4 && (e.length = 4),
    e)), !1))
}
```
python逆向实现方式
https://github.com/crj1998/PyInvest/blob/1838881b7eda1bfe17b505efdd5de263e530eb92/pyinvest/crawler/eastmoney/login.py#L21-L115

# 小结
分阶段多验证，利于节省服务器资源和用户友好。
东方财富网作为中国知名的平台，密码竟然还通过明文传输，属实是不应该。