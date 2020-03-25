This guide is written using information from my own setup (OSX). We have also had some contributors who used Windows without issues. If you have a different setup and run into issues please open a ticket.

1. Clone the repository (```git clone https://github.com/DuncanUszkay1/Patchwork```)
2. Install Rust following the instructions here: https://www.rust-lang.org/tools/install
4. Install Minecraft: https://www.minecraft.net/en-us/get-minecraft
5. Install version 1.13.2: https://help.mojang.com/customer/portal/articles/1475923-changing-game-versions
6. Open two console windows and move them into the project directory
7. Run ```cargo update``` in one of the two windows
8. In the first console: ```LOG=trace PORT=8601 PEER_PORT=8602 cargo run```
9. In the second console: ```LOG=trace PORT=8602 PEER_PORT=8601 cargo run```
10. Run Minecraft, and connect to localhost:8601
11. Run another window of Minecraft. Ignore the warning that pops up, click "Start Anyway"
12. In this second window, connect to localhost:8602
13. You should see something like this if your installation worked:
![Imgur link is down](https://i.imgur.com/frx7Z9c.png)

Otherwise, go ahead and make an issue. If there is something in this installation guide that you found to be wrong or misleading, also make an issue.