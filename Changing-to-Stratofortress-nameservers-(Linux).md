1. Open a terminal

2. Type in `sudo mv /etc/resolv.conf /etc/resolv.conf.backup`. Press enter.

3. Type in `sudo nano /etc/resolv.conf`. Press enter, and type in your password if prompted.

4. Edit the file so it looks like this:
```
nameserver 162.243.3.47
nameserver 8.8.4.4
```

5. Press Ctrl+X

6. Press Y, then press enter.

7. Restart your computer.