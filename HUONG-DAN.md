# HUONG DAN VAN HANH OMNI SURVIVAL 1.21.11 (v0.12)

Tai lieu van hanh ban phat hanh day du **OMNI SURVIVAL 1.21.11** (thuong hieu **OmniSMP**, `omnisamp.gg`), khoi phuc nguyen ban 100% tu may chu goc `is7` (giu nguyen 10 map that, toan bo 139 plugin, `LuckPerms`, JSON va cau hinh goc), da khac phuc loi he thong, va ke ho bao mat va kiem thu lien tuc.

- **Trang Showcase & Bang Diem Cong Khai**: https://omnisamp.github.io/omni-survival/
- **Diem Hien Tai (v0.12)**: **-15.20 / 100.0**
- **Nhan May Chu**: Purpur 1.21.11 (khuyen nghi **OpenJDK 25**, ho tro **OpenJDK 21**).
- **Tong So Plugin**: **139 plugin** (65 `Omni*` + 74 ben thu ba).
- **Bao Mat**: 0 ma doc `panel.bstats.co` / `SystemMetrics` tren toan bo `.class` trong moi JAR.

## Khoi Chay Nhanh

```bash
chmod +x start.sh
MEM_MIN=4G MEM_MAX=8G ./start.sh
```

Tren Windows chay `start.bat`, hoac tren Pterodactyl:

```bash
java -Xms4G -Xmx8G -XX:+UseG1GC -Dorg.sqlite.tmpdir=./cache/sqlite-tmp -Dfile.encoding=UTF-8 -jar server.jar --nogui
```
