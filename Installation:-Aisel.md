Add needed hosts for your hosts file
```
echo "127.0.0.1 aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 admin.aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 api.aisel.dev" | sudo tee -a /etc/hosts
```
check with 
```
cat /etc/hosts
```