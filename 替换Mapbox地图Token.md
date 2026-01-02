由于Mapbox的免费账号额度有限，建议参照以下教程，替换为自己的Token.

如果你不知道怎么操作可考虑[到本程序的赞助页面赞助本项目](https://lxfly2000.github.io/eewcn-res/link.htm?key=eewcnafdian)以使用程序自带的Token.
## Mapbox暗色样式文件
如需保持原来的暗色样式，请下载此文件，并解压`style.json`：

🔗 [Mapbox_Monochrome-for-EEW-CN.zip](https://github.com/user-attachments/files/19919358/Mapbox_Monochrome-for-EEW-CN.zip)
## 创建Mapbox样式
关于创建账号和Token等内容请自行查阅[Mapbox官网](https://lxfly2000.github.io/eewcn-res/link.htm?key=Mapbox)文档。
1. 登录Mapbox账号，进入 https://console.mapbox.com/studio 页面
2. 选择“New style”右边的🔽，点击“Upload”  
![选择Upload](https://github.com/user-attachments/assets/f6544944-b8bc-40e3-9359-b9de215bb07d)
3. 点击“Select a file”，选择`style.json`，然后点“Customize”  
![选择文件](https://github.com/user-attachments/assets/2d092822-ad4a-4326-a8d7-2c5e4e05e3ec)
4. 进入编辑页面后选择右上角“Share”  
![Share页面](https://github.com/user-attachments/assets/cd103d9f-f925-479b-91e7-055e14356c86)
5. 将Token和Style分别复制到设置文件中的`mapboxAccessToken`和`mapboxStyle`中。
## 如果你使用MapLibre
1. 按以上步骤配置好后，打开程序，正常情况下你应该会看到“不支持Mapbox链接”的提示  
![不支持Mapbox链接](https://github.com/user-attachments/assets/9d664b74-3021-48b3-a6d8-e572a9ca961c)
2. 在地图上右键选择“将Mapbox style转换为MapLibre style.json”  
![菜单](https://github.com/user-attachments/assets/6f0d0115-685a-4491-9bfd-8827ad19ca8d)
3. 重新启动程序。