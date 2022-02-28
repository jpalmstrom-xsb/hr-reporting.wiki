### Move File from Test to Live
```
sudo cp feedback.xsbrokers.com /etc/nginx/sites-enabled/feedback.xsbrokers.com
```

### Testing Nginx
```
sudo nginx -t
```

### Put changes into affect
```
sudo systemctl restart nginx
```

