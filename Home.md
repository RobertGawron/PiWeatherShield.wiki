PiWeatherShield wiki!

Reset Linux file permissions:

```
# In project main folder`

# 1. Set all to ug=rw, remove all others' permissions (removes x from everything)`
chmod -R ug=rw,o= .`
# 2. Add execute (x) back to directories only (so you can cd into them)`
find . -type d -exec chmod ug+x {} +`
```