* Bật Terminal thứ nhất lên chạy lệnh: 
    docker compose up

* Bât Terminal 2 chạy các lệnh sau đây:
```bash

    ssh uwu@localhost -p 2222
    sudo apt update
    sudo apt install xfce4
    sudo apt install tightvncserver
    vncserver :1
```


* Tiếp theo, tải tightvnc ở laptop cá nhân
    Nhập localhost:5901 vào phần remote host và nhấn connect
    Nhập mật khẩu

* Cuối cùng vào lại Terminal đầu tiên và gõ lệnh:

```bash
    docker compose down
```
DONE 