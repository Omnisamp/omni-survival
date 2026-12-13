# HƯỚNG DẪN VẬN HÀNH MÁY CHỦ OMNI SURVIVAL (1.21.11)

Tài liệu này tổng hợp toàn bộ cấu trúc máy chủ mới **OmniSurvival** (thương hiệu **OmniSMP / OMNI SURVIVAL**, tên miền `omnisamp.gg`), bao gồm: cách khởi động, danh sách toàn bộ plugin đã chuyển đổi sang hệ sinh thái `Omni*`, chi tiết bản vá triệt để lỗi `adaptercinematic` cùng Kho Thú Cưng Đa Hệ, 10 thế giới 1.21.11 xây dựng mới hoàn toàn, phễu tối ưu doanh thu Donate, và hướng dẫn đấu nối cổng nạp chính thức.

---

## 1. Tổng quan và Cách khởi động máy chủ

### Cấu trúc thư mục `/home/saly/OmniSurvival`

- `/home/saly/OmniSurvival/server/` : Thư mục chạy máy chủ chính thức (Purpur 1.21.11, 131 plugin chạy độc lập ổn định, 10 thế giới xây mới, `start.sh`).
- `/home/saly/OmniSurvival/server/optional-discord/` : Các plugin phụ trợ liên kết Discord (`DiscordSRV`, `InteractiveChatDiscordSrvAddon`, `OmniSignLink`) đã tách sẵn để máy chủ chạy độc lập không báo lỗi thiếu token/MySQL; kéo ngược vào `server/plugins/` khi cần dùng.
- `/home/saly/OmniSurvival/server/optional-network-mysql/` : 4 plugin agent đồng bộ MySQL cho mô hình cụm nhiều máy chủ (`OmniTopupBackend`, `OmniVoteBackend`, `OmniNetworkBackend`, `OmniBattlePass`); kéo lại vào `server/plugins/` khi bạn đấu nối hệ thống MySQL cụm Proxy.
- `/home/saly/OmniSurvival/src/` : Mã nguồn Java đã sửa và biên dịch sạch của 3 plugin cốt lõi (`OmniChillPets`, `OmniStore`, `OmniDonateCore`).
- `/home/saly/OmniSurvival/mapgen/` : Bộ sinh 10 bản đồ 1.21.11 (`build_all_maps.py`), bảng kiểm định (`verify_maps.py`), tọa độ gốc (`pins.json`) và siêu dữ liệu bản đồ (`build_meta.json`).
- `/home/saly/OmniSurvival/tools/` : Công cụ đồng bộ tọa độ (`sync_map_configs.py`), đổi tên JAR (`rebrand_jars.py`, `omni_plugin_map.json`) và dọn cấu hình (`scrub_and_fix_configs.py`).
- `/home/saly/OmniSurvival/qa/` : Kịch bản kiểm thử khởi động thực tế (`boot_and_verify.py`) và nhật ký chạy thử (`boot_test.log`).

### Yêu cầu môi trường và lệnh khởi chạy

- **Phiên bản Java bắt buộc**: OpenJDK 25 (`/usr/lib/jvm/java-25-openjdk-amd64`), do `FancyHolograms 2.12.0` biên dịch ở class version 69.0 (Java 25).
- **Cấu hình mạng mặc định trong `server/server.properties`**:
  - Hiện đang khóa an toàn ở `server-ip=127.0.0.1` và `server-port=25592` (`online-mode=false`, `level-name=new_overworld`) để thử nghiệm cục bộ.
  - Khi mở công khai hoặc nối qua Velocity/BungeeCord, đổi `server-ip=` (để trống) và `server-port=25565` (hoặc cổng backend tương ứng).
- **Khởi động máy chủ**:

```bash
cd /home/saly/OmniSurvival/server
MEM_MIN=4G MEM_MAX=8G ./start.sh
```

### Kết quả kiểm thử thực tế trên Purpur 1.21.11

- Thời gian khởi động đạt `Done`: ~59.6 giây với đầy đủ **131/131 plugin** (4 Paper + 127 Bukkit), **0 plugin bị tắt sớm**, **0 lỗi MySQL/HikariPool**, TPS ổn định **20.0**.
- Trợ lý dẫn đường đã đổi toàn bộ tên hiển thị từ `Lumi` sang **Slime** (`&a&lSLIME` trong `TargetTracker/config.yml`, ngôn ngữ `OmniWorldContent`, bổ sung lệnh `/slime`).
- Cả **10/10 thế giới** nạp và lưu thành công, đạt điểm kiểm định **Grade A (0 lỗi)** sau khi tắt máy chủ.
- Lệnh `petadmin hatch validate` xác nhận: `sân khấu: OK`, `không gian hoạt cảnh: OK`, `điểm về an toàn: OK`, `lưu trữ: OK`, `giao thức: ADAPTER_1_21_X_UNIVERSAL`, `sẵn sàng: true`.
- Lệnh `omnidonate status` xác nhận: `OmniDonateCore OK | PlayerPoints=true`.
- Lệnh `store reload` xác nhận: `Reloaded LeDatStore successfully` cùng `MMOItemsHook`, `NightcoreItemHook` và `SePay` sẵn sàng.

---

## 2. Bảng quy chiếu hệ sinh thái Plugin Omni

### 2.1. Ba plugin biên dịch mới từ mã nguồn sạch (Gradle + Java 21/25)

1. **`OmniChillPets-2.0.0-omni.jar`** (từ `zonecluck/LeDatChillPets`): Vá triệt để lỗi khóa protocol 1.21.4 (`adaptercinematic`), viết lại hệ thống dựng cảnh Per-Viewer Display Entities đa phiên bản, chống spam 3 lần trong chat, bổ sung Kho Sưu Tập Thú Cưng Đa Hệ và 3 loại Trứng Donate mới.
2. **`OmniStore-2.1.0-omni.jar`** (từ `zonecluck/LeDatStore`): Đổi tên sang `OmniStore` và **vô hiệu hóa hoàn toàn mã theo dõi ngầm `AntiLeakTracker.java`** (mã cũ tự động gửi địa chỉ IP ngoài, tên user hệ điều hành và đường dẫn thư mục máy chủ về Discord webhook của tác giả cũ mỗi lần bật server).
3. **`OmniDonateCore-1.0.0.jar`** (viết mới hoàn toàn bằng Java 21): Trung tâm phễu doanh thu Donate gồm Gói Nạp Đầu x5, Thẻ Tuần / Thẻ Tháng PvE, Giờ Vàng Flash Sale -60%, Quỹ Bảo Hiểm Gacha, Phát Lộc toàn máy chủ và Hào Quang VIP.

### 2.2. Toàn bộ 63 plugin nội bộ đã đổi tên sang `Omni*`

Trong quá trình đóng gói lại JAR, hệ thống cũng đã quét và vô hiệu hóa toàn bộ URL theo dõi ngầm (`discord.com/api/webhooks/`, `api.ipify.org`, bao gồm cả trong `VietCraftUpgrade` -> `OmniCraftUpgrade`) và gỡ bỏ vòng lặp phụ thuộc `MythicLib` cũ.

| Tên cũ | Tên mới (Omni) | Tên cũ | Tên mới (Omni) |
| :--- | :--- | :--- | :--- |
| `BreakHoodRanks` | `OmniRanks` | `LeDatMarry` | `OmniMarry` |
| `DungeonAtlas` | `OmniDungeonAtlas` | `LeDatNetwork-Backend` | `OmniNetworkBackend` |
| `IS7MCArsenal` | `OmniArsenal` | `LeDatOrder` | `OmniOrder` |
| `IS7MCBigUpdate` | `OmniWorldEvents` | `LeDatPhantoms` | `OmniPhantoms` |
| `IS7MCTerritory` | `OmniTerritory` | `LeDatPingTracker` | `OmniPingTracker` |
| `LDWarp` | `OmniWarp` | `LeDatPlatform` | `OmniPlatform` |
| `LeDatAEAddons` | `OmniAEAddons` | `LeDatPrettyEnchants` | `OmniPrettyEnchants` |
| `LeDatAutoCartGuard` | `OmniAutoCartGuard` | `LeDatQuests` | `OmniQuests` |
| `LeDatAutoCommand` | `OmniAutoCommand` | `LeDatRecombobulator` | `OmniRecombobulator` |
| `LeDatAxInventoryRestore` | `OmniInventoryRestore` | `LeDatSignLink` | `OmniSignLink` (optional) |
| `LeDatAxKoth` | `OmniKoth` | `LeDatSkills` | `OmniSkills` |
| `LeDatBGames` | `OmniBGames` | `LeDatSoul` | `OmniSoul` |
| `LeDatBattlePass` | `OmniBattlePass` | `LeDatSpawnEggGuard` | `OmniSpawnEggGuard` |
| `LeDatBetterRTP` | `OmniRTP` | `LeDatStages` | `OmniStages` |
| `LeDatBooster` | `OmniBooster` | `LeDatStore` | `OmniStore` |
| `LeDatBuilderWand` | `OmniBuilderWand` | `LeDatSuperAFK` | `OmniSuperAFK` |
| `LeDatBundle` | `OmniBundle` | `LeDatTotemGuard` | `OmniTotemGuard` |
| `LeDatChillPets` | `OmniChillPets` | `LeDatVisionGuard` | `OmniVisionGuard` |
| `LeDatChuyenXuBackend` | `OmniTopupBackend` | `LeDatVote-Backend` | `OmniVoteBackend` |
| `LeDatClone-Backend` | `OmniCloneBackend` | `STLHorseRace` | `OmniHorseRace` |
| `LeDatCosmetics` | `OmniCosmetics` | `SurvivalWorldContent` | `OmniWorldContent` |
| `LeDatDMGIndicator` | `OmniDMGIndicator` | `SynapseAiAnticheat` | `OmniAnticheat` |
| `LeDatExcellentCrates` | `OmniCrates` | `TrungHieuEquipmentBridge` | `OmniEquipmentBridge` |
| `LeDatFunnel` | `OmniFunnel` | `TrungHieuGift` | `OmniGift` |
| `LeDatHideName` | `OmniHideName` | `TrungHieuHarvest` | `OmniHarvest` |
| `LeDatItemsJoin` | `OmniItemsJoin` | `TrungHieuHomThinh` | `OmniSupplyDrop` |
| `LeDatKeepPerWorld` | `OmniKeepPerWorld` | `TrungHieuKeeper` | `OmniKeeper` |
| `LeDatLookUP` | `OmniLookUP` | `TurtleCore` | `OmniGuardCore` |
| `LeDatLottery` | `OmniLottery` | `TurtleGiftCode` | `OmniGiftCode` |
| `LeDatMMOUpgrade` | `OmniMMOUpgrade` | `TurtleTutorial` | `OmniGuide` |
| `VietCraftUpgrade` | `OmniCraftUpgrade` | `VietTextEngine` | `OmniTextEngine` |
| `VtChickenFarm` | `OmniChickenFarm` | (Viết mới) | `OmniDonateCore` |

---

## 3. Chi tiết bản vá lỗi `adaptercinematic` và Kho Thú Cưng Đa Hệ (`OmniChillPets 2.0.0`)

### 3.1. Ba nguyên nhân gốc gây lỗi cũ

1. **Khóa cứng protocol 1.21.4 trong `ProtocolGate.java`**: Bản cũ kiểm tra cứng cả server và client phải khớp đúng `1.21.4`. Khi máy chủ chạy Purpur `1.21.11` hoặc người chơi đi qua ViaVersion/proxy phiên bản khác, `ProtocolGate` từ chối toàn bộ yêu cầu ấp trứng và kích hoạt cơ chế rollback ("không trừ trứng").
2. **Gửi raw packet metadata cố định trong `PacketScene.java`**: Bản cũ tự lắp gói tin entity metadata theo cấu trúc riêng của 1.21.4, dễ sai lệch chỉ số metadata khi client dùng 1.21.5 - 1.21.11+.
3. **Lặp sự kiện tương tác gây spam 3 dòng chat liên tiếp**: Sự kiện `PlayerInteractEvent` (tay chính, tay phụ và click liên hoàn) không có bộ lọc chống trùng theo cửa sổ thời gian và không giới hạn tần suất gửi cảnh báo. Ngoài ra, người chơi đã có 1 pet (`OwnershipState.ACTIVE`) bị chặn im lặng khi muốn ấp thêm trứng mới.

### 3.2. Giải pháp đã triển khai trong `OmniChillPets 2.0.0`

- **Mở khóa đa phiên bản (`ADAPTER_1_21_X_UNIVERSAL`)**: Chấp nhận toàn bộ máy chủ `1.21.4 - 1.21.11+` và mọi Java client `>= 1.20.2`. Người chơi Bedrock (Geyser/Floodgate) hoặc client cũ `< 1.20.2` tự động chuyển sang chế độ `STAGE_FALLBACK` (vẫn ấp trứng bình thường tại sân khấu, không bao giờ bị chặn hay khóa trứng).
- **Dựng cảnh an toàn bằng Paper Per-Viewer Display Entities**: `PacketScene.java` dùng thực thể hiển thị riêng tư (`setVisibleByDefault(false)` + `viewer.showEntity(...)`) để chính Paper và ViaVersion tự động dịch chính xác metadata dây truyền cho mọi phiên bản client; góc quay camera dolly qua PacketEvents được áp dụng mềm và tự hạ cấp nếu client không hỗ trợ.
- **Chống lặp tin nhắn 3 lần**: Bổ sung bộ chặn lặp tương tác 400ms trong `EggProtectionListener.java` và bộ giới hạn thông báo giống nhau 3500ms trong `EggUseService.java`.
- **Kho Sưu Tập Thú Cưng Đa Hệ (Collection Vault)**:
  - Bổ sung 2 bảng SQLite `pet_collection` và `pet_hatch_history`.
  - Thêm tab **Kho Sưu Tập** tại ô số 47 trong GUI `/pet` để người chơi sở hữu nhiều thú cưng và chuyển đổi pet đang dẫn bất cứ lúc nào.
  - Mở trứng ra pet trùng tự động quy đổi thành **EXP thú cưng** và cộng **Điểm Bảo Hiểm Gacha** (`omnidonate addpity`) để kích thích người chơi nạp mua thêm trứng.
  - Bổ sung 3 loại Trứng Donate cao cấp trong `OmniChillPets/config.yml`: `epic_starter`, `legendary_egg`, `mythic_omni`.
  - Hỗ trợ song song cả hai nhóm Placeholder: `%omnichillpets_*%` và `%ledatchillpets_*%` (bao gồm `%omnichillpets_collection_count%`).

---

## 4. Toàn bộ lỗi tồn đọng đã xử lý triệt để

1. **Xóa 100% vật phẩm Nexo và glyph lỗi**: Thay thế toàn bộ `material: nexo:*`, loại bỏ tiêu đề `<glyph:...><shift:...>` lỗi ô vuông, đồng thời sửa 20 file trong `zMenu/patterns/` từng bị gắn `<white>쇍Thanh Việt Đặng` / `<white>쇍mocnap-claim-layout` làm hỏng toàn bộ 21 giao diện chi tiết của `/mocnap`.
2. **Sửa lỗi cú pháp MiniMessage**: Khắc phục hàng loạt thẻ `<gradient: ...>`, `<purpur>` và cặp thẻ `</yellow>` đóng lệch trong 23 file cấu hình `zMenu/inventories/MOCNAP/`.
3. **Sửa lỗi Netty NPE của `GrimAC`**: Bổ sung danh sách `checks:` hợp lệ cho mục `Simulation` và `Knockback` trong `GrimAC/punishments.yml` (trước đây để `null` gây lỗi Netty khi người chơi vào máy chủ).
4. **Dọn sạch xung đột `MythicLib`**: Gỡ vòng lặp phụ thuộc chéo với `OmniSkills`, loại bỏ 4 file kỹ năng rác `LostAssets_ClassPack_01..04`, kỹ năng mồ côi và điều kiện `cantarget` sai cú pháp.
5. **Chuẩn hóa `TAB` và Bảng điểm**: Đồng bộ đầy đủ 18 nhóm Rank vào `sorting-types` của `TAB/config.yml`, đổi toàn bộ thương hiệu sang `OMNI SURVIVAL` / `omnisamp.gg`.
6. **Ngắt 100% kết nối MySQL cũ `11.11.11.20` và Webhook cũ**: Chuyển toàn bộ plugin sang lưu trữ SQLite/H2 cục bộ, tắt tự động polling từ backend cũ trong `OmniTopupBackend`, xóa sạch webhook Discord cũ (kể cả dòng placeholder trong `zMenu/config.yml`) và xóa toàn bộ dữ liệu nhà `/home` cũ của người chơi máy chủ cũ trong `OmniWarp/homes.yml`.
7. **Gỡ bỏ trùng lặp `packetevents`**: Xóa bản thừa `packetevents-spigot-2.14.0.jar`, giữ duy nhất `packetevents-spigot-2.15.1.jar`.

---

## 5. Bản đồ và Tọa độ 10 Thế Giới 1.21.11 xây mới hoàn toàn

Toàn bộ 10 thế giới đã được dựng mới hoàn toàn theo chuẩn Anvil 1.21.11 (`DataVersion=4671`), dung lượng siêu gọn (~2.1 MB trước khi người chơi khám phá sinh tồn, giảm từ 8.94 GB bản đồ cũ bị phình Chunky), và đã xác thực 100/100 điểm tọa độ Spawn, Warp, NPC, Hologram, Portal, AFKZone, KoTH và Sân Khấu Ấp Trứng đều có mặt đất vững chắc cùng khoảng không thoáng trên đầu.

| STT | Tên Thế Giới | Chủ đề kiến trúc mới | Tọa độ Spawn | Lệnh `/warp` & Điểm nhấn chính |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Lobby` | Đại Thành Không Trung Omni (Thạch Anh, Đá Phiến, Đồng Xanh, Hoa Anh Đào) | `3600.5, 138, 3600.5` | `/warp spawn`, `/warp trade` (Chợ Đông), `/warp crates` & `/warp gacha` (Điện Kho Báu), `/warp donate` & `/warp rank` (Điện Vinh Quang `3606.5, 137, 3646.5`), `/warp top` (Bảng Vàng `3586.5, 137, 3632.5`), `/warp afk` (Vườn Anh Đào + `AxAFKZone`), `/warp fishing` (Hồ Ngọc Bích `3640.5, 148, 3498.5`), `/warp pvp` (Đảo Đấu Trường Trên Không `3391.5, 168, 3454.6`), Cổng Hố RTP (`3584..3594, 135, 3596..3604`), **Đấu Trường Ấp Trứng Thú Cưng** (`3691.3, 135, 3756.2`). |
| 2 | `dungeons3` | Lục Đại Pháo Đài Nguyên Tố + Doanh Trại | `-198.5, 90, -179.5` | `/warp dungeon`, Khu 4 NPC Trại Phó Bản (`-200, 69, -290`), 6 ải `OmniDungeonAtlas`: Ải 1 Thổ Mộc (`-65, 73, -143`), Ải 2 Hỏa Diệm (`-180, 73, 48`), Ải 3 Thủy Triều (`-56, 73, 158`), Ải 4 Phong Lôi (`51, 73, 98`), Ải 5 U Minh (`194, 71, 61`), Ải 6 Vô Cực (`112, 72, -87`). Ảnh bản đồ `OmniDungeonAtlas/map.png` đã kết xuất mới khớp 100%. |
| 3 | `Dungeon2` | Thánh Đường Cổ Ngữ Mái Vòm | `7.5, 35, 198.5` | `/warp dungeon2`, Sảnh Trên 5 NPC Phó Bản (`Y=35`) và Sảnh Dưới Chìa Khóa & Giao Dịch (`Y=33`). |
| 4 | `WorldBoss` | Đấu Trường La Mã Săn Boss Thế Giới | `0.5, 65, -24.5` | `/warp worldboss`, sàn đấu phẳng bán kính 32 khối không vật cản, khán đài 3 tầng và 16 đài lửa bao quanh. |
| 5 | `afk` | Đảo Suối Nước Nóng Hoa Anh Đào | `0.5, 70, 0.5` | `/warp afkzone`, gắn sẵn vùng nhận thưởng `AxAFKZone/zones/afk_world.yml` (`-24..24`). |
| 6 | `pvp` | Pháo Đài Đấu Sĩ và Đài Chiến Thần KoTH | `212.5, 74, 211.5` | `/warp arena`, Đài an toàn trên cao có NPC Bounty, 4 cầu dốc xuống sân đấu và **Đài Chiếm Đóng `OmniKoth`** (`omni_citadel_koth`) tại `208..216, 65..71, 231..239`. |
| 7 | `wedding_map` | Nguyện Đường Pha Lê và Vườn Hồng | `1595.4, 112, 1454.5` | `/warp wedding`, thảm hoa dẫn vào nhà nguyện mái vòm kính hồng và lễ đài vàng. |
| 8 | `new_overworld` | Thế Giới Sinh Tồn 1.21.11 (Seed mới) + Đồn Biên Viễn | `0.5, 76, 0.5` | `/warp survival`, công trình Đồn Biên Viễn an toàn với 4 tháp canh; `uid.dat` mới đã đồng bộ vào `OmniWorldContent/config.yml`. |
| 9 | `new_overworld_nether` | Địa Ngục 1.21.11 (Seed mới) | `0.5, 64, 0.5` | Pháo đài đá đen khởi đầu an toàn tại `0, 64, 0` (`DIM-1/region`). |
| 10 | `new_overworld_the_end` | Thế Giới Tận Cùng 1.21.11 (Seed mới) | `0.5, 64, 0.5` | Đài Hắc Diện Thạch khởi đầu an toàn tại `0, 64, 0` (`DIM1/region`). |

---

## 6. Hệ thống Tăng Doanh Thu và Phễu Donate (`OmniDonateCore` + `/cshop` + `/donate`)

Hệ thống được thiết kế theo mô hình phễu chuyển đổi từ mệnh giá nhỏ (kích hoạt giao dịch đầu tiên) lên các gói lặp lại hàng tháng, rank P2W có chỉ số rõ rệt và cơ chế giữ chân người chơi quay Gacha:

| Tính năng / Lệnh | Quyền lợi & Mục tiêu doanh thu | Nơi chỉnh cấu hình |
| :--- | :--- | :--- |
| **Trung tâm Nạp & Cửa Hàng** (`/cshop`, `/donate`) | Giao diện hợp nhất dẫn thẳng tới Quà Nạp Đầu, Thẻ Tháng, 6 Bậc Rank, Trứng Pet Donate, Flash Sale, Mốc Nạp và Bảo Hiểm Gacha. | `plugins/zMenu/inventories/CSHOP.yml` |
| **Quà Nạp Đầu x5 Giá Trị** (`/napdau`) | Mồi chuyển đổi mệnh giá thấp (chỉ từ 20.000đ / 20 Points) tặng ngay Trứng Sử Thi, vật phẩm khởi đầu và Danh Hiệu Nạp Đầu, kích thích người chơi mới nạp lần đầu. | `plugins/OmniDonateCore/config.yml` (`first-topup`) |
| **Thẻ Tuần và Thẻ Tháng Đặc Quyền** (`/thethang`) | Doanh thu định kỳ hàng tuần/tháng: tăng sát thương PvE (+12% đến +25%), tăng máu tối đa, tự động nhận Point mỗi ngày đăng nhập, giữ EXP khi chết và tăng tỷ lệ rơi đồ. | `plugins/OmniDonateCore/config.yml` (`passes`) |
| **6 Bậc Rank Huyết Thống VIP P2W** (`/rank`) | Thang nâng cấp 6 bậc (`VIP I`, `VIP II`, `VIP III`, `Huyết Quỷ`, `Vệ Thần`, `Thần Vương`) mở rộng số nhà `/sethome`, kho `/pv`, ô đấu giá `/ah`, lệnh tiện ích và quà nâng bậc giá trị cao. | `plugins/OmniStore/categories/rank.yml` |
| **Giờ Vàng Giảm Giá -60%** (`/flashsale`) | Tạo cảm giác khan hiếm theo khung giờ, tự động luân phiên giảm giá sâu vật phẩm/trứng/chìa khóa mỗi chu kỳ. | `plugins/OmniDonateCore/config.yml` (`flash-sale`) |
| **Quỹ Bảo Hiểm Gacha** (`/baohiem`) | Mỗi lần mở trứng/hòm xịt hoặc trùng pet đều tích Điểm Bảo Hiểm (`omnidonate addpity`), đủ mốc cho phép đổi thẳng Trứng Thần Thoại hoặc vật phẩm đỉnh cao, loại bỏ tâm lý nản chí khi quay gacha. | `plugins/OmniDonateCore/config.yml` (`pity`) |
| **Phát Lộc & Buff Toàn Máy Chủ** (`/nhanloc`) | Khi có người nạp lớn hoặc kích hoạt gói Phát Lộc, toàn bộ máy chủ nhận mưa xu/buff x1.5 EXP và hiển thị vinh danh người tài trợ, tạo hiệu ứng xã hội kích thích đua top nạp. | `plugins/OmniDonateCore/config.yml` (`donor-rain`) |
| **Hào Quang VIP** (`/haoquang`) | Hiệu ứng hạt ánh sáng độc quyền quanh nhân vật cho chủ sở hữu Thẻ Tháng hoặc Rank cao. | `plugins/OmniDonateCore/config.yml` (`aura`) |
| **21 Mốc Nạp Tích Lũy** (`/mocnap`) | Toàn bộ 21 mốc từ nhỏ đến 30 triệu đã sửa lỗi pattern và MiniMessage, hiển thị đầy đủ phần thưởng từng mốc. | `plugins/zMenu/inventories/MOCNAP/` |
| **Cửa Hàng Trứng Pet Donate** | Bán 3 loại Trứng Sử Thi / Huyền Thoại / Thần Thoại và Đá Tiến Hóa kết hợp trực tiếp với Kho Sưu Tập Thú Cưng mới của `OmniChillPets`. | `plugins/OmniStore/categories/pet.yml` |

### Các lệnh quản trị nhanh cho Admin

- `/omnidonate status` : Kiểm tra trạng thái cơ sở dữ liệu SQLite, kết nối PlayerPoints và sự kiện Phát Lộc.
- `/omnidonate reload` : Tải lại toàn bộ cấu hình gói nạp và tỷ lệ mà không cần khởi động lại server.
- `/omnidonate addpity <người_chơi> <điểm>` : Cộng điểm Bảo Hiểm Gacha (đã tự động gắn vào `OmniChillPets` và `OmniKoth`).
- `/omnidonate rain <người_tài_trợ>` : Kích hoạt sự kiện Phát Lộc toàn máy chủ.
- `/petadmin doctor` và `/petadmin hatch validate` : Kiểm tra sức khỏe hệ thống thú cưng và sân khấu ấp trứng.
- `/store reload` : Tải lại danh mục cửa hàng `OmniStore`.

---

## 7. Hướng dẫn kết nối SePay, Thẻ Cào và MySQL khi mở chính thức

Toàn bộ khóa bí mật, token và địa chỉ cơ sở dữ liệu cũ đã được xóa sạch khỏi bộ cài đặt để đảm bảo an toàn tuyệt đối. Khi đưa máy chủ lên vận hành chính thức, thực hiện 4 bước sau:

1. **Cổng chuyển khoản QR tự động SePay trong `OmniStore`**:
   - Mở file `server/plugins/OmniStore/config.yml`, tìm mục `sepay:`.
   - Điền `api_token` (thay cho chuỗi giữ chỗ `DIEN_TOKEN_SEPAY_TAI_DAY`), `bank_code`, `account_number`, `account_name` và tiền tố nội dung chuyển khoản (ví dụ `OMNI`).
   - Chạy `/store reload` để áp dụng ngay.
2. **Backend nạp thẻ / chuyển xu tập trung (tùy chọn khi chạy nhiều cụm server)**:
   - Nếu chạy đơn lẻ 1 cụm Survival: giữ nguyên chế độ SQLite/H2 cục bộ như hiện tại, không cần MySQL.
   - Nếu chạy nhiều cụm nối Proxy: mở `server/plugins/OmniTopupBackend/config.yml` và `server/plugins/OmniBattlePass/config.yml`, điền thông tin MySQL mới của riêng bạn và bật lại `enabled: true`.
3. **Liên kết Discord (tùy chọn)**:
   - Di chuyển các file cần thiết từ `server/optional-discord/` sang `server/plugins/`.
   - Điền Bot Token mới vào `server/plugins/DiscordSRV/config.yml` và thông tin MySQL mới vào `server/plugins/OmniSignLink/config.yml`.
4. **Mở cổng mạng công khai**:
   - Chỉnh `server/server.properties`: xóa `127.0.0.1` ở dòng `server-ip=` và đặt `server-port` theo cổng mở firewall (hoặc giữ `127.0.0.1` nếu đứng sau Velocity proxy).
   - Cập nhật lại `BungeeGuard` token trong `server/plugins/BungeeGuard/config.yml` nếu sử dụng proxy Velocity/BungeeCord.
