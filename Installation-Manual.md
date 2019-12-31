This guide is written using information from my own setup (OSX). If you have a different setup and run into issues please open a ticket.

1. Clone the repository (```git clone https://github.com/DuncanUszkay1/Patchwork```)
2. Install Rust following the instructions here: https://www.rust-lang.org/tools/install
3. Install Minecraft: https://www.minecraft.net/en-us/get-minecraft
4. Install version 1.13.2: https://help.mojang.com/customer/portal/articles/1475923-changing-game-versions
3. Open two console windows and move them into the project directory
2. In the first console: ```PORT=8601 PEER_PORT=8602 cargo run```
3. In the second console: ```PORT=8602 PEER_PORT=8601 cargo run```
4. Run Minecraft, and connect to localhost:8601
5. Run another window of Minecraft. Ignore the warning that pops up, click "Start Anyway"
6. In this second window, connect to localhost:8602
5. You should see something like this if your installation worked:
![Imgur link is down](https://i.imgur.com/frx7Z9c.png)

Otherwise, go ahead and make an issue. If there is something in this installation guide that you found to be wrong or misleading, also make an issue.