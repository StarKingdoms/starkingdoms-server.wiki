some lines you need to change

organized by file

for linux

**index.js**
Comment out these lines:

![image](https://user-images.githubusercontent.com/36366790/116629483-59c38c00-a91f-11eb-891f-8ee7c186981b.png)

Underneath them, change:

![image](https://user-images.githubusercontent.com/36366790/116629569-7eb7ff00-a91f-11eb-884d-a83a66b5b543.png)

to:

![image](https://user-images.githubusercontent.com/36366790/116629601-9099a200-a91f-11eb-9235-56f756b3f256.png)

**client.js**

Change:

![image](https://user-images.githubusercontent.com/36366790/116629629-a1e2ae80-a91f-11eb-8648-83d92b2740ca.png)

to:

![image](https://user-images.githubusercontent.com/36366790/116629653-aeff9d80-a91f-11eb-9cf2-2608b42ccf5f.png)


Move the entire repo to your Apache public doc directory.

Start index.js:
```
cd path/to/repo
sudo node .
```

If apache is running, game should now work.