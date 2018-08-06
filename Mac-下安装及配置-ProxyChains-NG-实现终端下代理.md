https://www.dreamxu.com/proxychains-ng/

### 安装
`brew install proxychains-ng`

### 配置
`vim /usr/local/etc/proxychains.conf`
在 [ProxyList] 下面（也就是末尾）加入代理类型，代理地址和端口 
例如使用 TOR 代理，注释掉原来的代理并添加
socks5  127.0.0.1 1080
默认都是 1080 端口