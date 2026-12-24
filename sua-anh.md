# Sửa ảnh · Edit photo

[← README](README.md) · Tiếng Việt + English

Sửa ảnh nhận một ảnh có sẵn rồi làm theo câu lệnh: đổi khung hình, bối cảnh, ánh sáng, xoá đồ vật. Hai bộ dưới đây là bộ đồ ELIO (Sienna) và bộ ảnh nam của một brand khách hàng khác. Bài kể đủ cách làm (tiếng Việt): [Background chụp ảnh quần áo bằng AI](https://emageai.studio/blog/background-chup-anh-quan-ao-bang-ai?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo), [Sửa ảnh AI theo yêu cầu](https://emageai.studio/blog/sua-anh-ai-theo-yeu-cau?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo), [Ảnh người mẫu nam bằng AI: ảnh chân dung](https://emageai.studio/blog/anh-nguoi-mau-nam-bang-ai-anh-chan-dung?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo).

*Edit photo takes an existing image and follows the prompt: new framing, setting or light, objects removed. Below: the ELIO outfit (Sienna) and a men's series for another client brand. Full walkthroughs (Vietnamese): links above.*

## Bộ đồ ELIO · ELIO outfit

### 1. Hàng cột, ánh sáng ngược · Colonnade, backlight

<img src="images/sua-anh-hang-cot.jpg" width="320" alt="Người mẫu AI đứng giữa hàng cột đá, ánh sáng ngược xuyên qua khe cột · AI model in a stone colonnade, backlight through the columns">

| | Tiếng Việt | English |
|---|---|---|
| Chế độ · Mode | Sửa ảnh | Edit photo |
| Ảnh cần sửa · Image to edit | Ảnh Sienna mặc bộ đồ ELIO (tạo trước đó trên Emage) | Earlier Emage image of Sienna in the ELIO outfit |
| Bối cảnh · Setting | 1 ảnh hàng cột làm tham chiếu (không đăng lại ở đây) | 1 colonnade reference photo (not republished) |
| Đi kèm · Also used | 2 ảnh mặt Sienna, 3 ảnh sản phẩm ELIO | 2 face photos of Sienna, 3 ELIO product photos |
| Model tạo ảnh · Image model | Seedream 5.5 | Seedream 5.5 |
| Ngày chạy · Run date | 16/12/2026 | 16 Dec 2026 |

**Câu đã chạy · Prompt as run** (tiếng Anh · English)

```
SHOT – Camera faces east toward the columns, side view, full body, 85mm. [... giữ nguyên phần pose ...] Soft backlight through the gaps between the columns creates a gentle rim light along her hair, shoulder and leg; light haze in the air; the columns fall into soft shadow. Same muted film look as the rest of the series, not golden or orange.
```

*Đoạn "[... giữ nguyên phần pose ...]" nằm đúng như vậy trong câu đã chạy, không phải chỗ bị cắt. · "[... giữ nguyên phần pose ...]" (Vietnamese for "keep the pose part as is") is literally in the prompt that ran; nothing was cut here.*

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
CẢNH – Máy hướng về phía đông, nhìn vào hàng cột, góc nghiêng, toàn thân, ống 85mm. [... giữ nguyên phần pose ...] Ánh sáng ngược dịu lọt qua khe giữa các cột, tạo viền sáng nhẹ dọc tóc, vai và chân; không khí hơi có sương; hàng cột chìm vào bóng mềm. Cùng tông phim trầm như cả bộ ảnh, không vàng hay cam.
```

### 2. Cận chất vải, giữ dáng · Fabric close-up, same pose

<img src="images/sua-anh-can-chat-vai.jpg" width="320" alt="Cận phần giữa thân người mẫu AI ngồi, thấy rõ chất da của áo và tua rua · Close-up of the seated AI model's midsection, leather texture and fringe visible">

| | Tiếng Việt | English |
|---|---|---|
| Chế độ · Mode | Sửa ảnh | Edit photo |
| Ảnh cần sửa · Image to edit | Ảnh Sienna ngồi, mặc bộ đồ ELIO (tạo trước đó trên Emage) | Earlier Emage image of Sienna seated in the ELIO outfit |
| Đi kèm · Also used | 2 ảnh mặt Sienna, 3 ảnh sản phẩm ELIO | 2 face photos of Sienna, 3 ELIO product photos |
| Model tạo ảnh · Image model | Nano Banana 3 | Nano Banana 3 |
| Ngày chạy · Run date | 16/12/2026 | 16 Dec 2026 |

**Câu đã chạy · Prompt as run** (tiếng Anh · English, giữ cả lỗi gõ "farrbic" · typo "farrbic" kept)

```
close up, focus on the farrbic, the part of middle of the body but still keep the posing
```

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
cận cảnh, tập trung vào chất vải, phần giữa thân người nhưng vẫn giữ nguyên dáng
```

**English** (cleaned up, not run)

```
close up, focus on the fabric, the middle part of the body, but keep the pose
```

## Bộ ảnh nam · Men's series

Bộ này chạy cuối tháng 11/2026. Emage Studio đã cập nhật nhiều lần từ đó, nên chạy lại hôm nay có thể ra khác. *This series was run in late November 2026. Emage Studio has been updated many times since, so a rerun today may differ.*

Đầu vào chung · Shared inputs: Sửa ảnh (Edit photo) · ảnh cần sửa là ảnh người mẫu nam tạo trước đó trên Emage (an earlier Emage image of the male model) · 3 ảnh mặt của người mẫu (3 face photos of the model) · 1 ảnh sản phẩm (1 product photo) · Seedream 5.5, trừ lượt 1 ở mục 3 (except run 1 in entry 3).

"Image 1" hay "Ảnh 1" trong câu là ảnh đang mở để sửa. *"Image 1" in these prompts is the image open for editing.*

### 3. Giữ đúng gương mặt, cận mặt · Keep the face, extreme close-up

Cùng một câu, chạy 2 lượt. Lượt 1 (25/11, GPT Image 2.6) ra ảnh trái. Lượt 2 (26/11, Seedream 5.5) chạy lại đúng câu đó trên ảnh trái, ra ảnh phải.

*One prompt, two runs. Run 1 (25 Nov, GPT Image 2.6) gave the left image. Run 2 (26 Nov, Seedream 5.5) ran the same prompt on the left image and gave the right one.*

<img src="images/sua-anh-giu-nguoi-can-mat-gpt.jpg" width="260" alt="Lượt 1, GPT Image 2.6: cận mặt người mẫu nam tóc vàng, cổ len lọ kéo lên cằm · Run 1, GPT Image 2.6: close-up of the blond male model, turtleneck pulled up to the chin"> <img src="images/sua-anh-giu-nguoi-can-mat-seedream.jpg" width="260" alt="Lượt 2, Seedream 5.5: cùng khung cận mặt · Run 2, Seedream 5.5: same close-up framing">

**Câu đã chạy · Prompt as run** (tiếng Anh · English)

```
@Image1 The person is exactly the one in Image 1. Keep the face, hair and every physical feature unchanged. Take only the identity from Image 1, not its pose, framing or background.
Straight-on extreme close-up at eye level. The face fills the frame, cropped through the top of the forehead. A fine knit turtleneck is pulled up over the chin to just below the lower lip, and the wide collar of a wool coat sits at the bottom edge. The head is level and perfectly still, the eyes look directly into the lens, open and calm, lips closed, no expression.
Bright, soft diffused daylight from the front, pale blue-white background, very shallow depth of field with the eyes sharp and the collar falling soft. Cool grey and white palette, unretouched true-to-life rendering. Quiet, pure, direct mood.
One single photograph. No text or logos anywhere in the image
```

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
@Image1 Người trong ảnh chính là người ở Ảnh 1. Giữ nguyên khuôn mặt, tóc và mọi đặc điểm cơ thể. Chỉ lấy danh tính từ Ảnh 1, không lấy dáng, khung hình hay nền.
Cận cảnh rất sát, chính diện, ngang tầm mắt. Khuôn mặt lấp đầy khung, cắt ngang đỉnh trán. Cổ áo len lọ mỏng kéo lên qua cằm tới ngay dưới môi dưới, cổ áo khoác dạ bản rộng nằm ở mép dưới. Đầu thẳng, hoàn toàn bất động, mắt nhìn thẳng vào ống kính, mở và bình thản, môi khép, không biểu cảm.
Ánh sáng ban ngày sáng, dịu, khuếch tán từ phía trước, nền trắng ngả xanh nhạt, độ sâu trường ảnh rất mỏng, mắt nét còn cổ áo nhoè mềm. Tông xám lạnh và trắng, không chỉnh sửa, đúng như thật. Không khí tĩnh, trong, trực diện.
Chỉ một bức ảnh. Không có chữ hay logo ở bất kỳ đâu trong ảnh.
```

### 4. Hai tay sau đầu, mắt nhìn xuống · Hands behind the head, eyes down

<img src="images/sua-anh-giu-nguoi-tay-sau-dau.jpg" width="320" alt="Người mẫu nam tóc vàng, hai tay đặt sau đầu, mắt nhìn xuống, áo khoác dạ xám · Blond male model, hands behind his head, eyes down, grey wool coat">

Seedream 5.5 · 26/11/2026

**Câu đã chạy · Prompt as run** (tiếng Anh · English)

```
@Image1 The person is exactly the one in Image 1. Keep the face, hair and every physical feature unchanged. Take only the identity from Image 1, not its pose, framing or background.
Tight head-and-shoulders close-up from the front. Both arms are raised with the hands behind the head, so the forearms and sleeves frame the face in the two upper corners. The head is tipped slightly forward and turned a little to one side; the eyes are cast down and away to the side, off-camera, with a faint tension in the brow and the lips closed. The face sits in the upper half of the frame, cropped at the top of the head, and the coat collar fills the lower half.
Soft overcast daylight from the front, pale cool-white background, slightly cool muted tones, soft contrast, fine film grain. Brooding, withdrawn mood.
Styling: charcoal grey felted wool coat with a wide collar and throat tab, ribbed knit cuffs.
One single photograph. No text or logos anywhere in the image
```

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
@Image1 Người trong ảnh chính là người ở Ảnh 1. Giữ nguyên khuôn mặt, tóc và mọi đặc điểm cơ thể. Chỉ lấy danh tính từ Ảnh 1, không lấy dáng, khung hình hay nền.
Cận đầu và vai, chính diện. Hai tay giơ lên, bàn tay đặt sau đầu, nên cẳng tay và tay áo đóng khung khuôn mặt ở hai góc trên. Đầu hơi cúi về trước và xoay nhẹ sang một bên; mắt nhìn xuống và ra phía bên, không nhìn máy, chân mày hơi căng, môi khép. Khuôn mặt nằm ở nửa trên khung, cắt ở đỉnh đầu, cổ áo khoác lấp nửa dưới.
Ánh sáng ban ngày âm u, dịu, từ phía trước, nền trắng lạnh nhạt, tông hơi lạnh và trầm, tương phản mềm, có hạt phim mịn. Không khí trầm tư, khép mình.
Trang phục: áo khoác dạ nỉ màu xám than, cổ rộng có quai cài ở cổ, bo tay len gân.
Chỉ một bức ảnh. Không có chữ hay logo ở bất kỳ đâu trong ảnh.
```

### 5. Chân dung editorial đen trắng · Black-and-white editorial portrait

<img src="images/sua-anh-chan-dung-editorial.jpg" width="320" alt="Người mẫu nam ngồi ghế gỗ, vest đen, cầm laptop, ảnh đen trắng góc thấp · Male model on a wooden chair in a black suit holding a laptop, low-angle black-and-white photo">

Seedream 5.5 · 26/11/2026 · Logo trên laptop đã được làm mờ khi đăng ở đây. *The laptop logo was blurred for this repo.*

**Câu đã chạy · Prompt as run** (tiếng Anh · English)

```
MINIMALIST LUXURY EDITORIAL PORTRAIT. NEUTRAL CONFIDENT EXPRESSION, CHIN SLIGHTLY ELEVATED, GAZING INTO THE DISTANCE. DRAMATIC LOW ANGLE MEDIUM SHOT, 35MM LENS PERSPECTIVE, SUBJECT SLIGHTLY RIGHT OF CENTER, STRONG SCULPTURAL SILHOUETTE, GENEROUS NEGATIVE SPACE ABOVE AND LEFT, MODERATE DEPTH OF FIELD. SEAMLESS OFF WHITE STUDIO BACKGROUND, COMPLETELY DISTRACTION FREE. LARGE DIFFUSED OVERHEAD SOFTBOX WITH SUBTLE DIRECTIONAL SIDE LIGHTING, DELICATE FACIAL HIGHLIGHTS, DEEP BLACK FABRIC SHADOWS, NEUTRAL WHITE BALANCE. MATTE WOOL SUITING TEXTURE, BRUSHED METALLIC LAPTOP FINISH, REALISTIC SKIN PORES, CLEAN GARMENT LINES. MONOCHROMATIC BLACK AND WHITE PALETTE. PREMIUM PHOTOGRAPHIC REALISM. LUXURY FINTECH CAMPAIGN AESTHETIC. -- SEED 4821
```

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
Ảnh chân dung editorial sang trọng, tối giản. Biểu cảm trung tính, tự tin, cằm hơi nâng, mắt nhìn xa. Góc thấp kịch tính, trung cảnh, phối cảnh ống 35mm, nhân vật hơi lệch phải, khối dáng rõ như điêu khắc, nhiều khoảng trống phía trên và bên trái, độ sâu trường ảnh vừa. Phông studio liền màu trắng ngà, không có gì gây xao nhãng. Softbox khuếch tán lớn trên đầu, thêm ánh sáng bên có hướng nhẹ, điểm sáng tinh tế trên mặt, bóng vải đen sâu, cân bằng trắng trung tính. Chất vải dạ mờ, laptop kim loại xước mờ, lỗ chân lông thật, đường may gọn. Bảng màu đen trắng đơn sắc. Chân thực như ảnh chụp cao cấp. Thẩm mỹ chiến dịch fintech sang trọng. -- SEED 4821
```

### 6. Xoá laptop, chụp cận, góc thấp · Remove the laptop, closer, low angle

Sửa tiếp từ ảnh ở mục 5. *Edited from the image in entry 5.*

<img src="images/sua-anh-xoa-laptop.jpg" width="320" alt="Cùng người mẫu nam sau khi xoá laptop, khung cận hơn, góc máy thấp · The same male model after removing the laptop, closer framing, low camera angle">

Seedream 5.5 · 26/11/2026 · Ở lượt này AI tự đổi áo vest sang màu sáng, câu lệnh không xin việc đó. Nhớ soi lại trang phục sau mỗi lần sửa. *In this run the AI also turned the suit jacket light-coloured, which the prompt did not ask for. Check the garment after every edit.*

**Câu đã chạy · Prompt as run** (tiếng Anh · English)

```
delete the macbook, and close up and low angle camera
```

**Tiếng Việt** (bản dịch, chưa chạy thử)

```
xoá chiếc macbook, chụp cận và để máy ở góc thấp
```

---

**Trước khi đăng:** đặt ảnh mới cạnh ảnh gốc, đếm lại số cúc, xem đường may, hoạ tiết và lai áo. Độ dài và độ ôm trên ảnh chỉ để tham khảo.

**Before posting:** put the new image next to the original, count the buttons, check seams, prints and hems. Length and fit in the image are only indicative.

_Ảnh người mẫu trong trang được tạo bằng AI. · The model images on this page are AI-generated._
