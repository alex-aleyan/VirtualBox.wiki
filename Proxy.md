cat /etc/enviroment:
  ```
  export https_proxy="http://<YOU PROXY HERE>:80/"
  export http_proxy="http://<YOU PROXY HERE>:80/"
  ```
Add this alias to bashrc: \
  ``` alias git="git -c http.sslVerify=false"```