# Hosting HawkHost có tốt không: tốc độ từ Singapore và Hong Kong, gói nào đủ dùng, gia hạn có đội giá? (bảng giá shared, VPS, reseller)

HawkHost tốt trong phân khúc hosting giá rẻ. Máy chủ chạy LiteSpeed Enterprise, ổ NVMe, có cPanel, 7 trung tâm dữ liệu trong đó có cả Singapore và Hong Kong, backup hằng ngày, hoàn tiền trong 30 ngày. Gói shared thấp nhất đang niêm yết **$62.60/năm**, tức $5.22/tháng khi trả theo năm, hoặc $5.99/tháng nếu trả theo tháng.

Ba thứ cần biết trước khi trả tiền: SLA chỉ 99,9%, không có datacenter tại Việt Nam, toàn bộ giao diện và support là tiếng Anh. Riêng VPS thì bản quyền cPanel phải mua thêm.

> **Chọn nhanh:** phần lớn người đọc chỉ cần gói shared thấp nhất. Hiện là **Starter, $62.60/năm** (~$5.22/tháng), chứa được nhiều tên miền phụ, chạy vài site WordPress nhẹ, có SSL, backup và cPanel. Một blog hoặc 3–5 site nhỏ thì không cần mua gì cao hơn.
> 👉 [Xem giá và đặt gói shared thấp nhất của HawkHost](https://my.hawkhost.com/aff.php?aff=18615&page=shared-web-hosting)

## Bảng giá HawkHost: bốn dòng sản phẩm và phần nào thực sự cần thiết

Trang chủ đang bán 6 gói shared mang tên Starter, Launch, Plus, Turbo, Ultra và Max. Turbo, Ultra, Max được xếp vào nhóm "High Performance", bản chất là semi-dedicated. Con số niêm yết công khai kiểm tra được chỉ có Starter; các gói còn lại đổi giá theo từng đợt khuyến mãi nên chỉ trang thanh toán mới đúng.

| Dòng sản phẩm | Giá đã kiểm tra | Phù hợp với | Khác biệt chính | Đặt hàng |
| --- | --- | --- | --- | --- |
| Shared (Starter → Max) | Starter **$62.60/năm** (~$5.22/tháng); $5.99/tháng nếu trả theo tháng | blog, site nội dung, nhiều site nhỏ chung một tài khoản | LiteSpeed Enterprise, NVMe, cPanel, addon domain | [Đặt](https://my.hawkhost.com/aff.php?aff=18615&page=shared-web-hosting) |
| Semi-Dedicated / High Performance (Turbo → Max) | từ **$21.76/tháng** (bảng giá 06/2026) | site đã vượt shared nhưng chưa muốn tự quản trị server | vẫn là shared nâng tài nguyên, không phải VPS | [Đặt](https://my.hawkhost.com/aff.php?aff=18615&page=shared-web-hosting) |
| Reseller (Bronze → Platinum) | từ **$32.09/tháng** (bảng giá 06/2026) | người bán lại hosting cho khách | cPanel/WHM, white-label, quản lý nhiều tài khoản | [Đặt](https://my.hawkhost.com/aff.php?aff=18615&page=reseller-hosting) |
| Cloud VPS | từ **$5.00/tháng**, chưa gồm bản quyền panel | cần root, tự dựng môi trường | KVM, NVMe, chọn OS, cài panel tính phí riêng | [Đặt](https://my.hawkhost.com/aff.php?aff=18615&page=cloud-hosting) |

Giá trên là USD, kiểm tra đầu tháng 12/2026, chưa gồm thuế và chưa tính khuyến mãi. Bảng dưới là cấu hình VPS chi tiết, đơn vị NT$ theo lần thu thập ngày 04/10/2026 — quy đổi và thuế có thể làm số tiền trong giỏ hàng khác đi.

| RAM | CPU | NVMe | Băng thông | Giá/tháng |
| --- | --- | --- | --- | --- |
| 1 GB | 1 nhân | 30 GB | 2 TB | NT$158.96 |
| 2 GB | 1 nhân | 55 GB | 4 TB | NT$317.92 |
| 4 GB | 2 nhân | 85 GB | 5 TB | NT$635.84 |
| 8 GB | 4 nhân | 165 GB | 6 TB | NT$1,271.68 |
| 16 GB | 6 nhân | 325 GB | 8 TB | NT$2,543.35 |
| 32 GB | 8 nhân | 650 GB | 16 TB | NT$5,086.70 |
| 64 GB | 16 nhân | 1.3 TB | 20 TB | NT$10,173.41 |

Reseller có ba bậc, tất cả đều chạy cPanel và không giới hạn băng thông: Bronze 30 GB NVMe (NT$381.18), Silver 45 GB (NT$715.00), Platinum 75 GB (NT$1,311.10).

## Điểm mạnh: LiteSpeed, NVMe và khoảng cách vật lý tới Việt Nam

Thứ đáng tiền nhất ở HawkHost là nền tảng máy chủ. Các gói shared và reseller dùng LiteSpeed Enterprise, kết hợp với plugin LSCache cho WordPress. HostDean trong bài đánh giá tháng 10/2026 ghi nhận cách nối này cải thiện trực tiếp thời gian xử lý PHP và khả năng chịu truy cập đồng thời, so với Apache thông thường. Ổ NVMe trên shared và reseller được gom thành cụm tốc độ cao, giúp giảm thời gian chờ I/O lúc nhiều người truy cập cùng lúc — đây là điểm khiến site WordPress ít bị "đứng hình" vào giờ cao điểm hơn so với hosting dùng SSD SATA.

Cấu hình thêm cũng có sẵn: Redis và Memcached bật được trong PHP Extensions rồi nối vào Object Cache của LSCache; máy chủ tương thích QUIC.cloud và Cloudflare. Một người dùng 4 năm (bài viết cập nhật 05/2022) cho biết từng chạy gói shared trên server Singapore với vài chục plugin nặng, đón khoảng 3.000 lượt truy cập/ngày và có cả WooCommerce mà chưa cần tối ưu gì.

Vị trí đặt máy chủ là lợi thế rõ rệt với người Việt. HawkHost có 7 datacenter: Dallas, Los Angeles, New York, Toronto, London, Singapore và Hong Kong. Singapore và Hong Kong cho độ trễ thấp nhất khi truy cập từ Việt Nam; nhiều bài đánh giá tiếng Việt cũ vẫn ghi HawkHost có server Amsterdam, thông tin đó đã lỗi thời — vị trí châu Âu hiện tại là London.

Phần miễn phí đi kèm khá đầy: SSL Let's Encrypt cho mọi tên miền, backup tự động hằng ngày (khôi phục qua Acronis trong cPanel), đội ngũ chuyển nhà miễn phí, Softaculous cài WordPress một cú nhấp, WordPress Toolkit kèm staging và Smart Updates, quét mã độc Imunify360. Có cả tính năng tăng tài nguyên 24 giờ khi cần — hữu ích cho vài ngày chạy chiến dịch.

## Chỗ chưa tốt: những khoản làm hóa đơn năm thứ hai khác năm đầu

**Giá gia hạn cao hơn giá chào.** Đây là điều dễ làm người mua hụt hẫng nhất. HawkHost giảm rất mạnh cho đơn đăng ký mới, nhưng mức giảm đó chỉ áp dụng cho kỳ thanh toán đầu tiên. Đợt Black Friday tháng 11/2026, gói Starter xuống $1.73/tháng và Turbo xuống $6.19/tháng, điều kiện là trả trước trọn 2 năm và mã chỉ có hiệu lực tới 16/11/2026. Hết kỳ đó, Starter quay về mức $62.60/năm, Turbo về quanh $21.76/tháng. Nói cách khác, $1.73/tháng là con số của 24 tháng gộp lại chia ra, bạn phải trả một lần khoảng $41,5 ngay từ đầu, rồi năm thứ ba tính lại từ giá gốc.

Cách so sánh đúng là lấy tổng chi 3 năm chia cho 36 tháng, không lấy giá tháng đầu. Với Starter, 2 năm khuyến mãi cộng 1 năm gia hạn rơi vào khoảng $104 — tức chưa tới $3/tháng, vẫn rẻ, nhưng gấp đôi con số $1.73 mà quảng cáo hiển thị.

👉 [Xem giá niêm yết và phí gia hạn hiện tại của từng gói](https://my.hawkhost.com/aff.php?aff=18615&page=shared-web-hosting)

**VPS không kèm cPanel miễn phí.** Bảng giá VPS chỉ tính phần máy chủ. Muốn dùng cPanel trên VPS, bạn trả thêm phí bản quyền, cộng các tùy chọn quản trị nếu cần. HostDean tính toán khoản này có thể khiến chi phí tháng cao hơn cả giá thuê một VPS nhỏ. Nếu quen dùng dòng lệnh, dựng LEMP hoặc dùng panel miễn phí thì khoản đó biến mất.

**SLA 99,9%, không phải 99,99%.** HawkHost cam kết 99,9% uptime và có cơ chế bồi thường khi không đạt, nhưng ngưỡng này là mức phổ biến của phân khúc giá rẻ, thấp hơn cam kết của các nhà cung cấp hướng doanh nghiệp. Theo dõi đa khu vực của HostDean cho thấy dịch vụ chạy sát mức công bố, gián đoạn thường ngắn và được xử lý nhanh. Con số 99,99% chỉ xuất hiện trong một bài review cá nhân, không phải cam kết chính thức — đừng dựa vào đó để tính toán.

**Live chat không phải lúc nào cũng có người.** Kênh chính vẫn là ticket, phản hồi trong thời gian công bố và thường đi thẳng vào cách xử lý. Chat trực tuyến hoạt động nhưng không ổn định, vấn đề phức tạp sẽ được đẩy sang ticket. Diễn đàn cộng đồng gần như không hoạt động, hỏi ở đó chậm hơn nhiều so với mở ticket.

**Không có gì dành cho doanh nghiệp lớn.** Cụm database được quản lý, WAF nâng cao, tự động chuyển vùng khi một datacenter gặp sự cố — những thứ này không nằm trong danh mục tiêu chuẩn. HawkHost bù bằng cách chạy tốt với Cloudflare và các lớp cache, nhưng nếu bạn cần kiến trúc chịu lỗi thật sự thì phải tự dựng hoặc tìm nhà cung cấp khác.

**Sự cố Hong Kong năm 2022.** Một đường truyền của server Hong Kong từng hỏng, khiến dịch vụ tại đó gián đoạn. Các bài viết ghi nhận thời gian khác nhau (vài giờ đến khoảng một ngày). Điều đáng chú ý là cách xử lý: HawkHost chuyển tài khoản của khách sang Singapore và không mất dữ liệu. Đây là sự cố cũ, không phản ánh tình trạng hiện tại, nhưng nói lên cách họ phản ứng khi có chuyện.

## Chọn gói nào cho trường hợp của bạn

**Một blog hoặc vài site WordPress nhẹ.** Starter là đủ. Gói này cho phép tạo nhiều addon domain trên cùng một cPanel, nên 5–10 site nhẹ dùng chung một tài khoản vẫn chạy ổn nếu bật cache. Một người dùng ghi nhận chạy nhiều site như vậy trên gói thấp nhất mà không gặp vấn đề, miễn là đừng nhồi site nặng vào cùng lúc.

**Site có vài nghìn khách/ngày, có bán hàng.** Lên semi-dedicated. Một người dùng 4 năm kể lại: gói shared chịu được khoảng 3.000 lượt/ngày, thỉnh thoảng CPU vượt ngưỡng vài giây vào giờ cao điểm; sau khi chuyển sang semi-dedicated, giờ cao điểm chỉ dùng 20% CPU và 400 MB RAM, phần lớn thời gian trong ngày ở mức 1–3%. Anh này ước tính gói đó chịu được vài chục nghìn lượt/ngày.

Cần phân biệt rõ: semi-dedicated vẫn là shared hosting được chia tài nguyên cao hơn, vẫn dùng cPanel, không cần bạn quản trị server. Nó không phải VPS — không có quyền root, không cài được phần mềm ngoài môi trường hosting. Nhiều bài tiếng Việt gộp hai thứ này làm một.

**Cần root, cần cài môi trường riêng.** Cloud VPS, và tính thêm tiền panel nếu muốn cPanel. VPS chạy KVM, có nhiều mẫu hệ điều hành.

👉 [Xem cấu hình và giá Cloud VPS của HawkHost](https://my.hawkhost.com/aff.php?aff=18615&page=cloud-hosting)

**Bán hosting cho khách.** Reseller dùng cPanel/WHM, có white-label để khách không thấy tên HawkHost. Đây là lựa chọn hợp lý cho người làm agency nhỏ hoặc bán gói hosting cho khách quen.

👉 [Xem các bậc reseller có WHM và white-label](https://my.hawkhost.com/aff.php?aff=18615&page=reseller-hosting)

## Thanh toán và hoàn tiền: phần ít bài viết nhắc

HawkHost tính bằng USD. Ngoài thẻ Visa, Mastercard, American Express, PayPal và Bitcoin, danh sách phương thức thanh toán hiện có VietQR, ZaloPay, cùng nhiều lựa chọn khu vực khác như PromptPay, QRIS, PayNow, GCash. Với người không có thẻ quốc tế, VietQR là cách gọn nhất: quét mã bằng app ngân hàng là xong, không cần đổi ngoại tệ hay mở thẻ tín dụng. Điều này ít được nhắc trong các bài review tiếng Việt.

Chính sách hoàn tiền 30 ngày áp dụng cho dịch vụ hosting. Tên miền đăng ký hoặc chuyển về, chứng chỉ SSL và một số dịch vụ bổ sung thường không nằm trong phạm vi hoàn tiền — đọc kỹ trước khi thanh toán để khỏi mất phần đó. Không có bản dùng thử miễn phí, 30 ngày hoàn tiền chính là khoảng thời gian để bạn thử thật.

## Câu hỏi thường gặp

**HawkHost có tốt không?**
Tốt so với mức giá. Nền tảng LiteSpeed và NVMe cho hiệu năng trên trung bình ở phân khúc rẻ, hạ tầng ổn định ở mức cam kết 99,9%, có backup và hoàn tiền. Điểm trừ là giá gia hạn, SLA không cao, và mọi thứ bằng tiếng Anh.

**Có server ở Việt Nam không?**
Không. Gần nhất là Singapore và Hong Kong. Cả hai đều cho tốc độ tốt khi truy cập từ Việt Nam; Singapore thường được đánh giá nhanh nhất, Hong Kong có lúc thuận hơn tùy tuyến cáp.

**Có hỗ trợ tiếng Việt không?**
Không. Ticket, chat, knowledge base đều bằng tiếng Anh. Nếu bạn cần gọi điện hỏi bằng tiếng Việt, hosting trong nước phù hợp hơn.

**Shared khác semi-dedicated ở chỗ nào?**
Cùng là hosting dùng chung, cùng cPanel, nhưng semi-dedicated có hạn mức CPU, RAM và I/O cao hơn nhiều. Không có root, không tự cài phần mềm ngoài. VPS mới là thứ cho bạn toàn quyền.

**Có được hoàn tiền nếu không hài lòng?**
Có, trong 30 ngày đầu, trừ tên miền, SSL và một số dịch vụ bổ sung.

**Giá gia hạn có tăng không?**
Có. Khuyến mãi chỉ áp cho kỳ đầu. Từ kỳ thứ hai, giá về mức niêm yết, gần với mặt bằng thị trường hơn nhiều so với con số bạn thấy lúc đăng ký.

## Trước khi bấm đặt hàng

Chọn theo nguyên tắc này: chỉ có blog và site nhẹ thì lấy Starter; có bán hàng, vài nghìn khách mỗi ngày thì lên semi-dedicated; cần root thì Cloud VPS và tự túc panel; bán lại cho khách thì reseller.

Hai việc cần kiểm tra ở trang thanh toán trước khi trả tiền. Thứ nhất, giá của kỳ gia hạn kế tiếp, không chỉ giá kỳ đầu — chênh lệch có thể gấp ba lần. Thứ hai, chọn đúng datacenter: Singapore hoặc Hong Kong cho người dùng Việt Nam, và bật backup tự động ngay sau khi tài khoản được kích hoạt, đừng chờ đến lúc cần khôi phục mới kiểm tra.

👉 [Bắt đầu với gói shared thấp nhất và kiểm tra giá gia hạn tại trang thanh toán](https://my.hawkhost.com/aff.php?aff=18615&page=shared-web-hosting)
