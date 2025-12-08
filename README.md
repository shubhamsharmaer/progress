if getting error(port already in use)
sudo lsof -i :port (here it will show the port with pid)
sudo kill -9 <PID>
