Welcome to the GDBS wiki!
ss config script
单端口格式：
{
  //使用当前服务器，填0.0.0.0
  "server":"0.0.0.0",
  //对外的服务端口,端口号随意，一般设置大于2048
  "server_port":8888,
  //本地IP和端口
  "local_address":"127.0.0.1",
  "local_port":1080,
  //shadowsocks密码，自己设置
  "password":"youpassword",    
  "timeout":600,
  //加密方式
  "method":"aes-256-cfb"
}






多端口格式：
{
  "server":"0.0.0.0",
  “port_password”:{
  “8888”:”123456”
  “8889”:”654321”
  },
  "local_address":"127.0.0.1",
  "local_port":1080,
  "timeout":600,
  "method":"aes-256-cfb"
}

