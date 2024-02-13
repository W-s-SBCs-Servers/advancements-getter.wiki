Here is the crontab I set up:

```sh
0 */6 6-22 * 1-5 python3 minecraft/advancements-getter/main.py "/home/servers/minecraft/amplified_public/world/advancements/*.json" > /home/servers/minecraft/amplified_public/advancement_scores.txt
30 */6 6-22 * 1-5 python3 minecraft/advancements-getter/scoreboard.py "/home/servers/minecraft/amplified_public/advancement_scores.txt" minecraft-amplified_public advancement_scores
0 */3 * * 0,6 python3 minecraft/advancements-getter/main.py "/home/servers/minecraft/amplified_public/world/advancements/*.json" > /home/servers/minecraft/amplified_public/advancement_scores.txt
30 */3 * * 0,6 python3 minecraft/advancements-getter/scoreboard.py "/home/servers/minecraft/amplified_public/advancement_scores.txt" minecraft-amplified_public advancement_scores
```