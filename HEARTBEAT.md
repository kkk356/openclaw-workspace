# HEARTBEAT.md

# 检查提醒文件
if [ -f memory/reminder-xiaohongshu.txt ]; then
  提醒用户：处理小红书skill设置
  - 下载服务器程序（xiaohongshu-mcp-linux-amd64 和 xiaohongshu-login-linux-amd64）
  - 扫码登录
  - 启动服务器
  
  删除提醒文件：rm memory/reminder-xiaohongshu.txt
fi
