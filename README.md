# Prompt tạo ảnh thời trang bằng AI · AI fashion photo prompts

**Tiếng Việt** · [English](#english)

Câu lệnh (prompt) thật đội Emage đã chạy trong [Emage AI Studio](https://emageai.studio/?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo), kèm đúng ảnh kết quả của từng câu. Mọi ảnh trong repo là ảnh Oanh ở đội Emage tạo ra và chọn dùng, không có ảnh minh hoạ lấy từ chỗ khác. Mỗi câu có cả tiếng Việt và tiếng Anh.

Cập nhật: 24/12/2026.

<p>
<img src="images/len-model-chinh-dien.jpg" width="180" alt="Lên Model: người mẫu AI mặc áo cổ yếm và chân váy tua rua đen, nền trắng">
<img src="images/sua-anh-hang-cot.jpg" width="180" alt="Sửa ảnh: người mẫu đứng giữa hàng cột, ánh sáng ngược">
<img src="images/makeup-toc-bob-retro.jpg" width="180" alt="Makeup & Tóc: tóc bob retro">
<img src="images/sua-anh-giu-nguoi-can-mat-seedream.jpg" width="180" alt="Sửa ảnh: cận mặt người mẫu nam, giữ đúng gương mặt">
</p>

## Mục lục

| File | Dùng khi | Số câu |
|---|---|---|
| [Lên Model](len-model.md) | Có ảnh sản phẩm, cần ảnh người mẫu mặc đúng món đó, nền trắng, đủ 3 góc | 3 |
| [Đổi Pose](doi-pose.md) | Giữ người mẫu và bộ đồ, đổi dáng | 2 |
| [Sửa ảnh](sua-anh.md) | Đổi khung hình, bối cảnh, ánh sáng, xoá đồ vật, giữ đúng một gương mặt qua nhiều ảnh | 6 |
| [Makeup & Tóc](makeup-toc.md) | Đổi kiểu tóc và makeup theo ảnh mẫu | 2 |
| [Soi ảnh trước khi đăng](soi-anh-truoc-khi-dang.md) | Trước khi đăng bất kỳ ảnh AI nào | – |

## Mỗi mục có gì

- **Ảnh kết quả:** đúng ảnh mà câu lệnh đó tạo ra.
- **Đầu vào:** chế độ trong Emage Studio, các ảnh đưa vào, model tạo ảnh (Seedream 5.5, Nano Banana 3 hoặc GPT Image 2.6) và ngày chạy.
- **Câu đã chạy:** chép nguyên văn, giữ cả lỗi gõ. Câu này đi cùng đúng các ảnh đầu vào ở trên mới ra được ảnh như vậy.
- **Bản dịch:** câu dịch sang ngôn ngữ còn lại, để shop hiểu và sửa theo đồ của mình. Bản dịch chưa chạy thử.

## Mấy điều rút ra từ các câu này

- Câu ngắn vẫn ra ảnh tốt khi ảnh đầu vào đủ, ví dụ "back view" hay "lấy cả make up và tóc". Phần lớn kết quả nằm ở ảnh sản phẩm, ảnh người mẫu và ảnh mẫu đưa vào.
- Muốn ra một bộ nhiều góc thì giữ nguyên câu, chỉ đổi phần góc chụp (front view, three-quarter view, back view), như 3 câu ở [Lên Model](len-model.md).
- Muốn giữ đúng một gương mặt qua nhiều ảnh, câu mở đầu bằng ý "chỉ lấy danh tính từ ảnh người mẫu, không lấy dáng, khung hình hay nền" (xem [Sửa ảnh](sua-anh.md)).
- Mỗi lần sửa chỉ xin một hai việc, ví dụ "xoá chiếc macbook, chụp cận, máy góc thấp".
- AI không đo được độ dài. Trước khi đăng, đặt ảnh mới cạnh ảnh sản phẩm để soi ([checklist](soi-anh-truoc-khi-dang.md)).

## Ảnh, quyền dùng và giấy phép

- Ảnh trong repo được tạo bằng AI trên Emage Studio. File ảnh có gắn nhãn nguồn AI (IPTC "trainedAlgorithmicMedia").
- Bộ áo cổ yếm và chân váy tua rua đen là đồ của ELIO. Sienna là người mẫu AI (nhân vật ảo) trong bộ ảnh của ELIO. Bộ ảnh nam dùng đồ và người mẫu của một brand khách hàng khác; người mẫu nam là người thật và đã đồng ý. Cả hai brand đã đồng ý cho Emage đăng các ảnh này.
- Logo thương hiệu khác trong ảnh đã được làm mờ.
- Ảnh tham chiếu dáng, bối cảnh, makeup mà đội Emage đưa vào không đăng lại ở đây. Mục nào có dùng thì chỉ tả bằng chữ.
- **Chữ** trong repo (câu lệnh, bản dịch, hướng dẫn) theo giấy phép [CC BY 4.0](LICENSE). **Ảnh** không nằm trong giấy phép đó: không dùng lại, không chỉnh sửa, không đăng lại ở nơi khác.
- Khi shop dùng các câu này cho ảnh của mình: chỉ dùng hình người đã đồng ý, và ghi rõ ảnh tạo bằng AI. [Luật Trí tuệ nhân tạo](https://congbao.chinhphu.vn/van-ban/luat-so-134-2025-qh15-468694.htm) có hiệu lực từ 01/3/2026 yêu cầu gắn nhãn dễ nhận biết cho hình ảnh AI mô phỏng ngoại hình người thật.

## Đóng góp

Câu gửi vào repo phải là câu đã chạy thật, kèm ảnh kết quả, ghi rõ ảnh đầu vào và model tạo ảnh. Không gửi ảnh của người chưa đồng ý.

## Thử với đồ của shop

Emage đang mở cho số lượng shop giới hạn, chưa tự đăng ký được. Shop để lại tên và Zalo/SĐT/email tại [form đăng ký dùng thử](https://emageai.studio/?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo#lead). Đội ngũ Emage sẽ liên hệ, chạy thử với ảnh sản phẩm của shop rồi tạo tài khoản cho shop.

Emage AI có gì mới: xem [các bản cập nhật](https://github.com/Entersight-Tech/emage-ai-release).

---

<a id="english"></a>

## English

Real prompts the Emage team ran in [Emage AI Studio](https://emageai.studio/?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo), each with the exact image it produced. Every image here was made and picked by Oanh on the Emage team; none are stock or borrowed examples. Every prompt comes in both Vietnamese and English.

Updated: 24 December 2026.

### Contents

| File | Use it when | Prompts |
|---|---|---|
| [Product to model](len-model.md) | You have product photos and need on-model photos of the exact item, white background, three angles | 3 |
| [Change pose](doi-pose.md) | Keep the model and outfit, change the pose | 2 |
| [Edit photo](sua-anh.md) | Change framing, setting or light, remove objects, keep one face across a series | 6 |
| [Makeup & hair](makeup-toc.md) | Change hairstyle and makeup from a reference | 2 |
| [Check before posting](soi-anh-truoc-khi-dang.md) | Before you post any AI photo | – |

### What each entry shows

- **Result:** the exact image that prompt produced.
- **Inputs:** the Emage Studio mode, the images that went in, the image model (Seedream 5.5, Nano Banana 3 or GPT Image 2.6) and the run date.
- **Prompt as run:** copied word for word, typos included. It produces that result only together with the inputs listed.
- **Translation:** the same prompt in the other language, so you can understand it and adapt it to your own garments. Translations have not been run.

### What these prompts show

- Short prompts work when the inputs are good, for example "back view" or "lấy cả make up và tóc" (take both the makeup and the hair). Most of the result comes from the product photos, the model photos and the references.
- For a multi-angle set, keep the prompt and change only the camera angle (front view, three-quarter view, back view), as in the three [Product to model](len-model.md) prompts.
- To keep one face across many images, open the prompt with "take only the identity from the model image, not its pose, framing or background" (see [Edit photo](sua-anh.md)).
- Ask for one or two changes per edit, for example "delete the macbook, and close up and low angle camera".
- AI cannot measure length. Before posting, compare the new image with the product photo ([checklist](soi-anh-truoc-khi-dang.md)).

### Images, rights and licence

- All images were generated with AI in Emage Studio. The files carry an AI source label (IPTC "trainedAlgorithmicMedia").
- The black halter top and fringe skirt are by ELIO. Sienna is an AI (virtual) model used in ELIO's shoots. The men's series uses the garments and model of another client brand; the male model is a real person who gave consent. Both brands agreed to let Emage publish these images.
- Other brands' logos in the images have been blurred.
- Pose, setting and makeup reference photos used by the Emage team are not republished here; where one was used, it is described in words.
- The **text** in this repo (prompts, translations, guides) is licensed under [CC BY 4.0](LICENSE). The **images** are not covered by that licence: do not reuse, edit or republish them.
- When you use these prompts on your own photos, use only images of people who have agreed, and label the results as AI-generated. In Vietnam, the [Law on Artificial Intelligence](https://congbao.chinhphu.vn/van-ban/luat-so-134-2025-qh15-468694.htm), in force since 1 March 2026, requires a clear label on AI images that simulate a real person's appearance.

### Contributing

Prompts added here must have been run, with the result image, the inputs and the image model stated. Do not send images of people who have not agreed.

### Try it on your own products

Emage is open to a limited number of shops and has no self sign-up yet. Leave your name and Zalo, phone or email in the [trial form](https://emageai.studio/?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo#lead). The Emage team will contact you, run a trial with your product photos and then set up your account.

What's new in Emage AI: see the [release notes](https://github.com/Entersight-Tech/emage-ai-release/blob/main/README.en.md).

---

Repo do đội [Emage AI](https://emageai.studio/?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo) (Entersight) soạn và cập nhật. Maintained by the Emage AI team at Entersight.
