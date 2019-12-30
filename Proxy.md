cat /etc/enviroment:
  ```
  export https_proxy="http://<YOU PROXY HERE>:80/"
  export http_proxy="http://<YOU PROXY HERE>:80/"
  ```
Add this alias to bashrc (https://gist.github.com/evantoli/f8c23a37eb3558ab8765): \
  ``` alias git="git -c http.sslVerify=false"```