
how to install stepzen on local server docker 

1. เตรียมเครื่อง graphql 

install docker 

ติดตั้ง nodejs  #ที่เครื่อง Stepzen 

sudo apt update && sudo apt upgrade -y  

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

node -v
npm -v

install stepzen cli   #ที่เครื่อง Stepzen 

npm install -g stepzen

2. start server stepzen เพื่อให้ stepzen จะสรา้ง container ให้ 2 ตัว 

stepzen service start   


3. docker ps -a #check status container 


4. stepzen login --config ~/.stepzen/stepzen-config.local.yaml  #login เข้าใช้งาน local server 

 
5. stepzen deploy  #เเบบปกติ 

stepzen start --dashboard=local --port=5001  #เเบบมี หน้า ui dashboard 

6. stepzen whoami --apikey   #ดู key ของ api local server docker 


7. login กลับเข้า saas 
