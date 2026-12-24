# Soi ảnh AI trước khi đăng · Check AI photos before posting

[← README](README.md) · Tiếng Việt + English

Công cụ nào cũng có lúc sai chi tiết quần áo. Google cũng ghi điều này trong [trang Mặc thử](https://support.google.com/googleshopping/answer/16253678?hl=vi). Đặt ảnh AI cạnh ảnh sản phẩm thật rồi soi từng dòng. Ví dụ trong repo này: ở [Sửa ảnh, mục 6](sua-anh.md#6-xoá-laptop-chụp-cận-góc-thấp--remove-the-laptop-closer-low-angle), câu lệnh chỉ xin xoá laptop nhưng AI đổi luôn màu áo vest.

*Every tool sometimes gets garment details wrong. Google says so too on its [virtual try-on page](https://support.google.com/googleshopping/answer/16253678?hl=en). Put the AI image next to the real product photo and check each line below. Example from this repo: in [Edit photo, entry 6](sua-anh.md#6-xoá-laptop-chụp-cận-góc-thấp--remove-the-laptop-closer-low-angle) the prompt only asked to remove the laptop, but the AI also changed the jacket colour.*

| Chỗ hay sai · Common error | Cách soi · How to check |
|---|---|
| Hoạ tiết, chữ in bị vẽ lại · Prints and lettering redrawn | Đặt cạnh ảnh sản phẩm, so từng mảng hoạ tiết · Compare each part of the print with the product photo |
| Hàng cúc, túi lệch số · Wrong number of buttons or pockets | Đếm cúc, đếm túi trên cả hai ảnh · Count buttons and pockets in both images |
| Đường may, lai áo · Seams and hems | So vị trí đường may và kiểu lai · Compare seam positions and hem style |
| Màu vải lệch theo ánh sáng · Fabric colour shifted by the lighting | Coi hai ảnh trên cùng một màn hình · View both images on the same screen |
| Gương mặt đổi giữa các ảnh · Face changes between images | Dùng cùng một ảnh người mẫu cho cả bộ · Use the same model photos for the whole set |
| Độ dài áo, váy khác hàng thật · Length differs from the real garment | Ảnh sản phẩm không có thước đo, nên so với hàng thật · A product photo has no ruler; compare with the real item |
| Phần lưng AI tự nghĩ ra · Back of the garment invented by the AI | Không có ảnh mặt sau thì đừng dùng ảnh quay lưng để bán · Without a photo of the back, don't sell with a back view |
| Đồ bị đổi khi chỉ xin sửa chỗ khác · Garment changed when you asked for another edit | Soi lại trang phục sau mỗi lần sửa · Re-check the garment after every edit |
| Tay, ngón tay, phụ kiện · Hands, fingers, accessories | Đếm ngón tay, xem túi, kính, trang sức có giống thật · Count fingers; check bags, glasses and jewellery match the real ones |
| Logo, chữ của thương hiệu khác · Other brands' logos or text | Xoá hoặc làm mờ trước khi đăng · Remove or blur before posting |

Thêm · Also:

- Ghi "Ảnh người mẫu được tạo bằng AI" ở phần mô tả. *Write "model photos are AI-generated" in the description.*
- Ảnh đại diện trên Shopee vẫn nên là ảnh thật shop tự chụp ([quy định của Shopee](https://help.shopee.vn/portal/4/article/77246)). Kích thước ảnh từng sàn: [bài kích thước ảnh sản phẩm](https://emageai.studio/blog/kich-thuoc-anh-san-pham-shopee-tiktok-shop-lazada?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo). *On Shopee (Vietnam), the main product image should still be a real photo the shop took ([Shopee's rules](https://help.shopee.vn/portal/4/article/77246), Vietnamese). Image sizes per marketplace: [product image size guide](https://emageai.studio/blog/kich-thuoc-anh-san-pham-shopee-tiktok-shop-lazada?utm_source=github&utm_medium=referral&utm_campaign=prompt-repo) (Vietnamese).*
- Ảnh AI không cho biết size hay độ ôm. Vẫn ghi số đo trên trang sản phẩm. *An AI image says nothing about size or fit. Keep the measurements on the product page.*
