# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối, mặt đường có độ bóng ướt nhưng hầu như không thấy hạt mưa rơi và sương mù rất nhạt so với yêu cầu S-01 (mưa 42, sương 12). Xe buýt Fuso Rosa nằm chắn vuông góc ngang hai làn đường, bánh trước bên phải bị hẫng/lơ lửng khỏi mặt đường và đầu xe sát hàng rào bên phải (phi thực tế). Đường hoàn toàn vắng xe khác và chỉ có 1 người đi bộ (không đạt mật độ 40 xe / 20 người); người đi bộ đi ngang hoàn toàn phía trước thân xe buýt, không bị che khuất.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 42×128 px) có mask và bbox rất sát đối tượng (bao đúng cả gương chiếu hậu xe buýt). Không sót vật thể nào nhìn thấy và không có nhãn nhiễu visibility thấp; cả hai nhãn đều đạt chuẩn để giữ lại.
- Cần cải thiện kịch bản: Kiểm tra cao độ tiếp đất (`z-offset`/physics settle) và va chạm khi spawn xe buýt, xoay xe theo góc hợp lý (15°–30° hoặc đỗ song song lề đường) thay vì chắn ngang 90°; tăng mật độ xe/người gần ego-vehicle và tăng hiệu ứng mưa rơi (`precipitation` 60–80).

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối có ánh đèn đường phản chiếu lên mặt đường ướt nhưng không thấy rõ mưa rơi hay sương mù, đường vắng tanh không có xe nào khác. Lỗi xuyên vật thể (clipping) rất nghiêm trọng: thân cây xanh trên dải phân cách đâm xuyên thẳng qua phần đuôi và cửa kính xe buýt, bánh sau chìm vào mép vỉa hè, còn mũi xe gần như đâm vuông góc vào bức tường bê tông bên phải. Người đi bộ vẫn lặp lại đúng 1 nhân vật mặc đồ nâu vàng như ảnh 01, đi sát ngay trước đầu xe buýt.
- Nhận xét nhãn: Mask của `bus #1` (vis=0.94) tách rất chính xác phần thân cây và tán lá đâm xuyên qua thân xe, bbox ôm sát xe; `person #3` (vis=1.00, 48×145 px) cũng rất khít và không sót vật thể. Tuy nhiên vì bản thân ảnh bị lỗi clipping vật lý quá nặng, nên loại cả khung hình này khỏi tập huấn luyện thực tế thay vì chỉ giữ nhãn.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm với vật tĩnh (cây, vỉa hè, tường) trước khi spawn xe buýt; đặt xe buýt đúng hướng làn đường thay vì xoay ngang 90°; random blueprint ngoại hình và trang phục người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư chập tối có đèn đường và đèn giao thông, mặt đường ướt nhẹ nhưng gần như không thấy vệt mưa rơi và sương mù. Xe buýt Fuso Rosa nằm ngang giữa ngã tư (không bị xuyên vật cản như ảnh 02 nhưng vẫn đỗ vuông góc cắt qua vạch vàng kép khá gượng gạo). Không có xe khác nào trong khung hình (rất thưa so với yêu cầu tối đa 40 xe), người đi bộ vẫn cùng 1 nhân vật đồ nâu vàng đi ngang ngay giữa thân xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 40×120 px) có mask và bbox bám sát đối tượng, không bỏ sót vật thể nào và không có nhãn nhiễu. Chất lượng nhãn đạt chuẩn để giữ lại.
- Cần cải thiện kịch bản: Spawn thêm xe lưu thông trong bán kính gần ego-vehicle (15–40 m) thay vì rải đều toàn bản đồ Town03; tăng mưa (`precipitation` 60–80) và vũng nước (`precipitation_deposits` 70–90); thay đổi góc đặt xe buýt và tạo thêm người đi bộ bị che khuất một phần phía sau mũi/đuôi xe.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Khung cảnh tối hơn (độ sáng trung bình ~69.5), có đèn đường hắt lên tường bê tông và thêm 1 xe con màu đỏ (`car #16`) chạy ở nhánh đường bên phải — bắt đầu có phương tiện khác nhưng vẫn thưa hơn kịch bản S-01. Lỗi vị trí phi thực tế: phần đuôi xe buýt trèo hẳn lên vỉa hè bên trái và bị thân cây che nhẹ, còn người đi bộ (vẫn cùng 1 model đồ nâu vàng) đang đi trên vỉa hè sát bánh sau xe buýt thay vì băng qua lòng đường phía trước xe. Mưa và sương vẫn rất mờ nhạt.
- Nhận xét nhãn: `bus #1` (vis=0.93) bị thân và tán cây bên trái che một phần nhưng mask cắt theo tán lá chính xác và bbox ôm sát; `person #3` (vis=1.00, 44×123 px) và `car #16` (vis=1.00, 129×39 px) đều có mask và bbox rất khít, rõ nét. Không sót đối tượng nào; cả 3 nhãn đều đạt chuẩn giữ lại.
- Cần cải thiện kịch bản: Ràng buộc điểm spawn xe buýt nằm hoàn toàn trong lòng đường (không leo vỉa hè/dải phân cách); đặt quỹ đạo người đi bộ băng ngang lòng đường phía trước mũi xe buýt thay vì đứng trên vỉa hè cạnh bánh sau; tăng hiệu ứng mưa rơi.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera đặt quá gần xe buýt (xe chiếm 713/960 px bề ngang khung hình, gần hơn khoảng 10–12 m yêu cầu), trời chập tối, mặt đường bóng nhẹ nhưng hầu như không thấy hạt mưa. Lỗi vị trí: xe buýt chắn ngang cả hai chiều đường, bánh trước trèo lên bậc vỉa hè lát gạch bên phải và chạm sát chậu hoa, phần đuôi vươn ra ngoài lề trái. Người đi bộ vẫn lặp lại cùng 1 model mặc đồ nâu vàng đi ngang trước thân xe.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 46×156 px) có mask và bbox sát vật. Tuy nhiên có nhãn nhiễu nặng là `car #4` (bbox 77×5 px, vis=0.01, chỉ 55 px) — chỉ là một dải mảnh không thể nhận ra là ô tô ló ra dưới gầm xe buýt, cần lọc bỏ khi huấn luyện. (Vật màu đỏ nhỏ phía xa sát đầu xe buýt là bốt/vật tĩnh nền, không cần gán nhãn).
- Cần cải thiện kịch bản: Hậu xử lý lọc bỏ mọi nhãn có `visibility < 0.10` hoặc kích thước box nhỏ hơn 15 px; kiểm soát chặt khoảng cách ego-bus trong dải 10–15 m và kiểm tra va chạm với vỉa hè/chậu hoa khi spawn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong chập tối (độ sáng ~71.5), mặt đường bên trái có vũng nước phản chiếu ánh đèn khá tốt nhưng vẫn gần như không thấy mưa rơi và sương mù. Xe buýt nằm vuông góc chắn ngang đường, mũi xe dí sát hàng rào trước ngôi nhà bên phải nên trông gượng ép. Không có xe cộ hay người đi bộ nào khác ngoài 1 nhân vật quen thuộc đi ngang trước thân xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 44×138 px) có mask và bbox ôm sát đối tượng, không sót vật thể nào và không có nhãn nhiễu. Đạt chuẩn về mặt nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt xuôi theo hướng cua của làn đường (tránh mũi xe đâm sát hàng rào nhà dân); bổ sung thêm xe ngược chiều hoặc xe đi sau cùng người đi bộ thứ hai bị che khuất một phần; tăng rõ hạt mưa rơi.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bối cảnh đường đôi chập tối, có thêm ô tô xanh đen (`car #12`) ở làn bên trái và ánh đèn phản chiếu từ 1 xe con khác (`car #7`) bị che khuất phía sau xe buýt — mật độ khá hơn phần lớn các ảnh khác nhưng vẫn chưa thấy rõ mưa rơi và sương mù. Xe buýt vẫn bị lỗi đỗ ngang 90° khiến phần đuôi trèo lên dải phân cách bên trái và đầu xe gần sát tòa nhà gạch đỏ bên phải; người đi bộ vẫn lặp lại đúng 1 nhân vật đồ nâu vàng.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00, 38×119 px) và `car #12` (vis=0.94, 207×71 px, cắt nhẹ mép trái) đều có mask và bbox rất sát, nên giữ lại. Riêng `car #7` (bbox 82×18 px, vis=0.18, 885 px) chỉ lộ đúng phần gầm và ánh đèn dưới bụng xe buýt, rất khó nhận diện là ô tô bằng mắt thường — nên lọc bỏ (hoặc đánh dấu `ignore`) để tránh gây nhiễu cho detector 2D.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc nhãn theo `visibility >= 0.20` (hoặc chiều cao box >= 20 px) cho các xe bị che gần hết dưới gầm xe buýt; tránh đặt xe buýt vắt lên dải phân cách và đa dạng hóa người đi bộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh bị spawn vào trong hầm chui (tunnel) sáng đèn (độ sáng trung bình 98.2), làm mất hoàn toàn điều kiện "đêm mưa ngoài trời" của kịch bản S-01, trong khi mặt đường trong hầm lại ướt bóng phản chiếu khá phi lý. Nghiêm trọng hơn, xe buýt nằm xoay ngang chắn kín trọn lòng hầm từ cột bê tông bên trái đến tường gạch trắng bên phải — tình huống bất khả thi ngoài thực tế. Người đi bộ (vẫn cùng 1 model) đứng ngay trước phần đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 49×138 px) có mask và bbox khít. Tuy nhiên `car #2` (bbox 38×9 px, vis=0.03, 185 px) là một vệt rất nhỏ dưới gầm đuôi xe buýt ngay sau chân người đi bộ, không thể nhận diện bằng mắt thường nên bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các waypoint nằm trong hầm chui (`tunnel`) khỏi danh sách spawn cho kịch bản đêm mưa; kiểm tra bề rộng làn đường trước khi đặt xe buýt và lọc bỏ nhãn có `visibility < 0.10`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bối cảnh trước tòa nhà trắng có đèn sáng (độ sáng 100.3, sáng hơn nhiều so với cảm giác đêm mưa), mặt đường bóng nhẹ nhưng hầu như không thấy mưa rơi hay sương mù. Xe buýt nằm ngang đường và bánh trước lao hẳn lên bậc vỉa hè bên phải sát tòa nhà. Đường hoàn toàn vắng phương tiện khác, chỉ có duy nhất 1 người đi bộ quen thuộc mặc đồ nâu vàng băng ngang trước thân xe.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 43×133 px) có mask và bbox bám rất sát (mask xe buýt xử lý chuẩn cả phần kính nhìn xuyên ra tòa nhà phía sau), không bỏ sót đối tượng nào và không có nhãn nhiễu.
- Cần cải thiện kịch bản: Giảm độ sáng tổng thể (tắt/giảm cường độ đèn môi trường hoặc chỉnh `sun_altitude_angle` xuống −12° đến −15°), bật rõ hạt mưa; ràng buộc xe buýt nằm trong lòng đường không leo vỉa hè và thêm phương tiện xung quanh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối hơn (~68.0), mặt đường có các mảng bóng dạng tam giác trông khá giả (artifact đổ bóng trên mặt đường) và gần như không thấy mưa rơi. Lỗi vị trí nặng: đầu xe buýt lao hẳn lên bãi cỏ lề đường bên phải khiến bánh trước lún nhẹ vào cỏ. Người đi bộ (vẫn cùng 1 model đồ nâu vàng) đi ngang ngay trước bánh sau xe buýt, phần đầu trùng vào vùng tối chữ CARLA làm độ tương phản rất thấp; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 45×129 px) có mask và bbox sát vật, không sót đối tượng và không có nhãn nhiễu. Dù nhãn đúng, ảnh bị lỗi xe lao lên bãi cỏ nên cần xem xét loại hoặc sinh lại.
- Cần cải thiện kịch bản: Kiểm tra loại mặt đường (`lane_type == Driving`) cho cả 4 bánh xe buýt khi spawn để tránh lao lên bãi cỏ/vỉa hè; đổi trang phục người đi bộ đa dạng màu sắc và đặt vị trí băng qua gần mũi xe buýt hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường ngoại ô cạnh tường gạch đỏ, trời chập tối nhưng hầu như không thấy hạt mưa rơi hay sương mù; mặt đường lộ rõ các ô vuông ghép texture (tiling artifact) khi phản chiếu ánh sáng nên trông khá giả. Xe buýt nằm vuông góc chắn ngang đường, mũi xe sát mép vỉa hè cỏ bên phải và bánh trước có cảm giác hơi hẫng nhẹ. Không có bất kỳ xe khác hay người đi bộ thứ hai nào; người chính vẫn lặp lại đúng 1 model đồ nâu vàng.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 38×115 px) có mask và bbox ôm sát đối tượng, không bỏ sót vật thể nào và không có nhãn nhiễu. Đạt chuẩn về mặt nhãn.
- Cần cải thiện kịch bản: Đổi chất liệu mặt đường hoặc tăng mưa rơi/vũng nước để giảm lộ ô vuông texture; thêm phương tiện giao thông xung quanh và thay đổi góc đỗ xe buýt cùng ngoại hình người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khung cảnh khá sáng (độ sáng trung bình 100.1) cạnh khu chung cư màu be, gần như không có cảm giác đêm mưa hay sương mù. Camera đứng khá gần (xe buýt rộng 680 px), bánh trước xe buýt hơi lún nhẹ vào mặt đường và nằm ngang cắt qua vạch vàng kép. Đường hoàn toàn vắng xe khác; người đi bộ (vẫn cùng 1 model) đi ngang ngay trước bánh sau bên trái, phần đầu trùng lên mảng màu tối chữ CARLA khiến độ tương phản kém.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 52×146 px) có mask và bbox bám sát, không sót vật thể và không có nhãn nhiễu. Đạt chuẩn giữ lại về mặt nhãn.
- Cần cải thiện kịch bản: Giảm độ sáng môi trường xuống đúng mức chập tối/đêm (`sun_altitude_angle` −12° đến −15°), giữ khoảng cách camera–xe buýt đúng 10–12 m và bổ sung xe cộ/người đi bộ khác.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bắt đầu thấy rõ hiện tượng lặp bối cảnh (cùng đoạn đường dọc bức tường bê tông như ảnh 02 và 04). Có chút sương mù quanh đèn đường rõ hơn các ảnh trước nhưng vẫn không thấy hạt mưa rơi. Lỗi vị trí nặng: mũi xe buýt đâm sát vuông góc vào bức tường bê tông bên phải (đèn pha chiếu một đốm tròn sáng gắt lên tường), đuôi xe vươn qua dải phân cách. Có 2 ô tô bị khuất phía sau xe buýt (`car #17` ló đầu xe bên trái đuôi bus và `car #2` khuất dưới gầm).
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 36×113 px) rất sát. `car #17` (23×29 px, vis=0.27, 410 px) lộ rõ góc đầu xe và đèn pha bên trái đuôi xe buýt — có thể giữ làm ca che khuất mạnh (`occluded`). Riêng `car #2` (80×6 px, vis=0.03, chỉ 144 px) chỉ là dải pixel cực mỏng dưới gầm đuôi xe buýt, mắt thường không nhận ra được nên cần lọc bỏ.
- Cần cải thiện kịch bản: Mở rộng đa dạng vị trí spawn trên nhiều tuyến phố/bản đồ khác (Town01, Town05, Town10HD) để tránh lặp bối cảnh; bật kiểm tra va chạm tường và lọc bỏ nhãn có `visibility < 0.10`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lặp bối cảnh gần như trùng khớp với ảnh 04 (cùng ngã rẽ bức tường bê tông và cùng chiếc ô tô đỏ chạy bên phải), chỉ khác góc camera lùi/dịch nhẹ khiến không còn thân cây che đuôi xe buýt. Đuôi xe buýt vẫn trèo lên dải phân cách bên trái, người đi bộ (cùng 1 model đồ nâu vàng) bước ra giữa lòng đường trước thân xe. Mưa rơi và sương mù vẫn rất mờ nhạt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00, 48×140 px) và `car #14` (vis=0.97, 181×59 px, cắt nhẹ ở mép phải) đều có mask và bbox chính xác, không bỏ sót đối tượng và không có nhãn nhiễu. Đạt chuẩn giữ lại về mặt nhãn nhưng bị trùng lặp nền với ảnh 04.
- Cần cải thiện kịch bản: Tăng khoảng cách tối thiểu giữa các điểm spawn (ví dụ >= 50 m) hoặc đổi bản đồ để tránh trùng cảnh; giữ xe buýt nằm gọn trong lòng đường và tăng hiệu ứng mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường dọc bức tường bê tông giống ảnh 02 và 13. Lỗi vật lý rõ rệt: bánh sau của xe buýt bị lún/cắt phẳng phần đáy vào dải phân cách bê tông bên trái, trong khi mũi xe hướng vuông góc sát bức tường bên phải. Đường hoàn toàn vắng xe khác; người đi bộ (vẫn cùng 1 model) đứng sát ngay trước bánh trước xe buýt. Hầu như không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 38×122 px) có mask và bbox ôm sát đối tượng, không sót vật thể và không có nhãn nhiễu. Tuy nhãn sạch nhưng ảnh lặp bối cảnh và lỗi lún bánh xe.
- Cần cải thiện kịch bản: Kiểm tra va chạm dải phân cách/vỉa hè trước khi spawn xe buýt, phân tán vị trí spawn sang các khu vực khác của bản đồ và bổ sung giao thông nền gần camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Một trong số rất ít ảnh có xuất hiện người đi bộ thứ hai (`person #7`, nữ mặc áo xanh lá đứng trên vỉa hè bên phải) — tuy nhiên người này đứng lộ thiên hoàn toàn chứ không bị khuất sau xe buýt như kịch bản đề cập. Đường khu dân cư khá sáng (93.3), mặt đường bóng nhẹ nhưng hầu như không thấy mưa rơi. Xe buýt nằm ngang chắn kín lòng đường, bánh trước chạm sát mép vỉa hè ngay trước mặt `person #7`; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00, 48×145 px) và `person #7` (vis=1.00, 53×187 px) đều có mask và bbox cực kỳ sắc nét (tách rõ phần đầu `person #7` với gương chiếu hậu xe buýt), không sót đối tượng và không có nhãn nhiễu. Đạt chuẩn giữ lại.
- Cần cải thiện kịch bản: Bổ sung thêm nhiều người đi bộ đa dạng tương tự nhưng đặt cả ở trạng thái bị xe buýt che khuất một phần (visibility 0.3–0.7); xoay góc xe buýt hợp lý hơn và tăng mưa rơi.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Lặp bối cảnh đường ngoại ô cạnh tường gạch đỏ giống ảnh 11 nhưng camera tiến gần hơn (xe buýt rộng 656 px). Mặt đường tiếp tục lộ rõ các mảng vuông texture lặp lại và gần như không thấy mưa rơi hay sương mù. Xe buýt nằm vuông góc chắn cả hai chiều đường, mũi xe gần chạm lề phải; đường vắng tanh không có xe khác và người đi bộ vẫn lặp lại đúng 1 model đồ nâu vàng đi ngang ngay trước bánh sau.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 53×148 px) có mask và bbox rất sát, không bỏ sót đối tượng và không có nhãn nhiễu. Đạt chuẩn về mặt nhãn.
- Cần cải thiện kịch bản: Tránh lặp lại vị trí spawn gần nhau trên cùng tuyến đường, cải thiện hiệu ứng mưa/vũng nước và tăng mật độ xe lưu thông gần ego-vehicle.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Camera đứng quá gần xe buýt (xe rộng tới 726/960 px — lớn nhất trong cả lô, gần hơn nhiều so với yêu cầu 10–12 m), trời khá sáng (94.2), mặt đường bóng loáng nhưng không thấy hạt mưa rơi. Lỗi vị trí: xe buýt chắn kín cả hai làn đường hẹp, đuôi xe trèo lên vỉa hè bên trái và đầu xe gần chạm hàng rào gỗ trắng bên phải. Đường vắng hoàn toàn phương tiện khác; người đi bộ vẫn là cùng 1 model đi ngang trước thân xe.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 52×163 px) có mask và bbox ôm sát đối tượng, không sót vật thể và không có nhãn nhiễu.
- Cần cải thiện kịch bản: Khóa khoảng cách ego–bus trong khoảng 10–15 m để khung hình có bối cảnh xung quanh (tránh bus chiếm quá 75% chiều rộng ảnh); kiểm tra bề rộng đường trước khi spawn xe buýt ngang đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh ngã tư chập tối (độ sáng ~71.1) có đèn tín hiệu đỏ và mặt đường có vũng nước phản chiếu ánh sáng khá tự nhiên — là một trong số ít ảnh mà xe buýt nằm gọn trong lòng đường không đâm tường hay leo vỉa hè. Tuy nhiên xe buýt vẫn dừng vuông góc 90° ngay trên vạch dừng, không có xe khác lưu thông và gần như không thấy mưa rơi; người đi bộ (vẫn cùng 1 model) đứng xoay nghiêng ngay trước giữa thân xe.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 27×126 px) có mask và bbox bám rất sát, không sót đối tượng và không có nhãn nhiễu. Đây là một trong những ảnh sạch nhất trong lô để giữ lại.
- Cần cải thiện kịch bản: Giữ nguyên kiểu bối cảnh ngã tư rộng như ảnh này nhưng bổ sung thêm xe dừng đèn đỏ/xe cắt ngang, tăng hạt mưa rơi (`precipitation` 60–80) và đa dạng hóa người đi bộ (thêm người khuất một phần sau đầu/đuôi xe buýt).

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu cạn bằng thép, trần cầu che khuất bầu trời nên làm giảm cảm giác đêm mưa ngoài trời và mặt đường hầu như không thấy hạt mưa. Lỗi xuyên vật thể (clipping) nặng: đầu xe buýt và gương chiếu hậu bên phải đâm sát/xuyên vào trụ cầu bê tông lớn bên lề phải. Đường vắng xe khác; người đi bộ (vẫn cùng 1 model đồ nâu vàng) đi ngang sát bánh trước xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 41×128 px) có mask và bbox sát vật (mask xe buýt tách chính xác ranh giới với trụ cầu bê tông ở phần kính trước). Không có nhãn nhiễu, nhưng vì lỗi xe đâm vào trụ cầu nên cần cân nhắc loại khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Kiểm tra va chạm với trụ cầu và vật tĩnh trước khi spawn xe buýt; loại bỏ các đoạn đường quá hẹp dưới gầm cầu nếu muốn đặt xe buýt xoay ngang. 

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh ngã tư gần cầu cạn, ánh sáng chập tối (92.4), mặt đường bóng nhẹ nhưng hầu như không thấy hạt mưa rơi. Điểm cộng là có 1 ô tô xanh đen (`car #4`) bật đèn pha ở làn bên trái bị đuôi xe buýt che mất nửa sau, và xe buýt nằm trong lòng ngã tư không bị xuyên tường. Tuy nhiên xe buýt vẫn nằm vuông góc 90° chắn ngang đường và người đi bộ vẫn lặp lại đúng 1 model đồ nâu vàng.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00, 54×154 px) và `car #4` (vis=0.58, 129×77 px) có mask và bbox rất chuẩn, đặc biệt `car #4` là mẫu che khuất một nửa rất đáng giữ lại. Tuy nhiên có nhãn nhiễu cực đoan là `car #2` (6×2 px, vis=0.00, chỉ 9 px ở mép bánh sau xe buýt) — hoàn toàn vô hình bằng mắt thường, bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc tự động các nhãn có `visibility < 0.10` hoặc `visible_pixels < 200`; tăng hiệu ứng hạt mưa rơi và đa dạng hóa ngoại hình người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Ảnh tiếp tục bị spawn vào trong hầm chui (tunnel) giống ảnh 08, làm sai hoàn toàn bối cảnh "đêm mưa ngoài trời" của S-01. Phần đuôi xe buýt bị cột bê tông lớn bên trái che khuất/dính sát, mũi xe chắn ngang gần hết lòng hầm. Đường hoàn toàn vắng xe khác; người đi bộ (vẫn cùng 1 model) đi ngang sát bánh trước xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.86) bị cột bê tông che phần đuôi trái nhưng mask tách theo mép cột rất chính xác; `person #3` (vis=1.00, 44×137 px) sát vật và không có nhãn nhiễu. Dù nhãn hình học chuẩn, ảnh sai bối cảnh đêm mưa (trong hầm) nên cần lọc bỏ khỏi lô đúng kịch bản.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ waypoint trong hầm chui (`tunnel`) khỏi tập điểm spawn cho kịch bản S-01; kiểm tra va chạm cột/tường trước khi đặt xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất trong cả lô (độ sáng trung bình 110.4), trông giống ban ngày âm u hơn là chập tối/đêm (`−8°`), hoàn toàn không thấy mưa rơi hay sương mù. Lỗi vị trí nghiêm trọng: bánh trước xe buýt trèo lên hẳn bậc vỉa hè bên phải và bị lún phần đáy lốp vào nền vỉa hè, mũi xe dí sát cửa kính nhà dân; đường vắng xe khác và người đi bộ vẫn lặp lại cùng 1 model đi ngang giữa thân xe.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 49×153 px) có mask và bbox bám sát, không sót vật thể và không có nhãn nhiễu. Tuy nhãn sạch nhưng ảnh vừa sai điều kiện ánh sáng tối vừa lỗi xe leo/lún vỉa hè.
- Cần cải thiện kịch bản: Giảm độ sáng tổng thể (`sun_altitude_angle` xuống −12° đến −15°), bật rõ mưa rơi; ràng buộc cả 4 bánh xe buýt nằm trên làn đường chạy xe (`Driving`) và thêm phương tiện xung quanh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Ảnh lỗi vật lý nghiêm trọng nhất trong cả lô: xe bị spawn trong hầm chui (sai điều kiện đêm mưa) và một cột bê tông khổng lồ giữa hầm đâm xuyên cắt đôi thân xe buýt, nuốt mất toàn bộ bánh sau và phần giữa xe. Người đi bộ (`person #3`) đứng ngay trước vùng bóng tối đặc của cột bê tông nên gần như hòa lẫn vào nền tối, rất khó thấy bằng mắt thường.
- Nhận xét nhãn: `bus #1` (vis=0.66) bị tách thành 2 mảnh mask rời nhau ở hai bên cột bê tông nhưng bbox 2D vẫn bao chung một khung lớn phủ qua cả cột; `person #3` (vis=1.00, 53×150 px) ôm sát người. Bắt buộc loại bỏ hoàn toàn ảnh này khỏi tập huấn luyện vì lỗi xuyên vật thể quá phi thực tế.
- Cần cải thiện kịch bản: Loại bỏ waypoint hầm chui và bật kiểm tra va chạm (`collision check`) bắt buộc khi spawn xe buýt; tránh đặt người đi bộ trong vùng bóng tối đặc không có nguồn sáng chiếu tới.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong số rất ít ảnh có độ tối đúng chất đêm (độ sáng 40.0), bối cảnh vạch kẻ sang đường (zebra crossing) gần bùng binh rất phù hợp với kịch bản S-01, có thêm ô tô đỏ (`car #6`) bật đèn pha ló đầu ra trước mũi xe buýt. Tuy nhiên vẫn chưa thấy rõ hạt mưa rơi, người đi bộ vẫn lặp lại cùng 1 model đồ tối màu khó tách khỏi nền thân xe, và có xe khuất hoàn toàn phía sau đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00, 33×117 px) và `car #6` (vis=0.46, 57×36 px) đều có mask và bbox sát vật, rất đáng giữ lại (đặc biệt `car #6` là ca che khuất một nửa tự nhiên). Riêng `car #2` (3×3 px, vis=0.00, chỉ 7 px cạnh bánh sau xe buýt) là điểm nhiễu vô hình, bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Giữ mức ánh sáng đêm và bối cảnh vạch sang đường như ảnh này, tăng rõ hạt mưa rơi (`precipitation` 65–80), đa dạng hóa màu trang phục người đi bộ và áp dụng bộ lọc nhãn `visibility >= 0.15`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại đoạn đường dưới cầu thép giống ảnh 20 (chỉ lùi camera nhẹ), ánh sáng khá sáng (94.9), mặt đường lộ rõ các ô vuông ghép texture (tiling artifact) và gần như không thấy mưa rơi. Xe buýt nằm vuông góc chắn ngang cả hai chiều đường, mũi xe sát mép vỉa hè bên phải; người đi bộ vẫn cùng 1 model đi ngang trước thân xe; phía tít xa dưới gầm cầu bên trái có 1 xe con rất nhỏ.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00, 48×146 px) sát vật. Riêng `car #4` (9×4 px, vis=1.00, chỉ 27 px) dù có `visibility=1.00` nhưng quá xa và quá nhỏ (chỉ như một chấm mảnh không thể nhận diện là ô tô), nên lọc bỏ theo ngưỡng kích thước tối thiểu (`< 15×15 px`) để tránh gây nhiễu cho model.
- Cần cải thiện kịch bản: Kết hợp lọc nhãn theo cả `visibility` lẫn kích thước pixel tối thiểu (`min(w, h) >= 15 px` hoặc diện tích >= 250 px²); phân tán điểm spawn tránh lặp đoạn gầm cầu và tăng hiệu ứng mưa rơi.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất trong cả lô (độ sáng 30.7), chụp ngay đoạn dốc cửa hầm có tường bê tông hai bên. Lỗi xuyên vật thể nghiêm trọng: bức tường bê tông đen đặc chiếm gần 1/3 khung hình bên trái và phần đuôi xe buýt đâm xuyên thẳng vào tường (mất 20% thân xe), đầu xe dí sát vách tường phải. Người đi bộ (`person #3`) đứng sát mép tường tối đen nên gần như không thể nhìn thấy bằng mắt thường; không có mưa rơi hay xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.80) và `person #3` (vis=1.00, 29×131 px) có mask và bbox sát về mặt tọa độ, không có nhãn nhiễu. Tuy nhiên ảnh lỗi xe đâm xuyên tường cửa hầm và người chìm hoàn toàn trong bóng tối nên cần loại bỏ khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Loại bỏ các waypoint khu vực cửa hầm/dốc hầm hẹp, bật kiểm tra va chạm với tường chắn và bổ sung ánh sáng đèn đường/đèn pha chiếu rõ vùng người đi bộ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại bối cảnh khu chung cư màu be giống ảnh 12, độ sáng khá cao (93.5) và gần như không thấy mưa rơi hay sương mù. Đây là ảnh thứ 2 (và cuối cùng) trong cả lô có người đi bộ thứ hai (`person #29`, nam mặc áo ca-rô quay lưng trên vỉa hè mép phải), nhưng cũng đứng lộ thiên chứ không khuất sau xe buýt. Bánh trước xe buýt hơi lún nhẹ vào mặt đường, xe chắn ngang cả hai làn và không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00, 53×152 px) và `person #29` (vis=1.00, 40×92 px) đều có mask và bbox bám rất sát, không bỏ sót đối tượng nào và không có nhãn nhiễu. Đạt chuẩn về mặt nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí spawn tránh trùng lặp bối cảnh ảnh 12, tăng mưa và giảm độ sáng đúng mức đêm mưa, đồng thời đặt thêm người đi bộ thứ hai ở vùng bị xe buýt che khuất một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bối cảnh ngã tư chập tối có đèn giao thông (đèn vàng bên trái, đèn đỏ phía sau), mặt đường bóng nhẹ nhưng hầu như không thấy hạt mưa rơi hay sương mù. Xe buýt nằm vuông góc chắn ngang làn đường, mũi xe sát cột đèn giao thông bên phải và bánh trước chạm mép vỉa hè. Đường hoàn toàn vắng xe khác; người đi bộ (vẫn lặp lại đúng 1 model đồ nâu vàng) đi ngang ngay trước bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 40×131 px) có mask và bbox rất sát, không sót vật thể và không có nhãn nhiễu. Đạt chuẩn giữ lại về mặt nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa mũi xe buýt với cột đèn/vỉa hè, bổ sung thêm xe dừng đèn đỏ và xe lưu thông quanh ngã tư, tăng hiệu ứng mưa rơi (`precipitation` 60–80).

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại bối cảnh đoạn đường dọc bức tường bê tông (tương tự các ảnh 02, 04, 13, 14, 15). Lỗi vị trí nặng: mũi xe buýt đâm sát vuông góc vào bức tường bê tông bên phải (đèn pha hắt một mảng sáng trắng gắt thẳng lên tường), đuôi xe sát dải phân cách. Có 1 xe con (`car #2`) bị khuất gần hết phía sau xe buýt, chỉ lộ hai mảnh bánh nhỏ ở gầm đuôi xe. Mưa rơi vẫn hầu như không thấy; người đi bộ vẫn là cùng 1 model quen thuộc.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00, 38×117 px) có mask và bbox sát vật. Riêng `car #2` (81×11 px, vis=0.09, 428 px) chỉ lộ phần lốp/gầm rất mảnh dưới đuôi xe buýt, mắt thường gần như không thể nhận ra là ô tô — nên lọc bỏ theo ngưỡng `visibility < 0.15` (hoặc chiều cao < 15 px).
- Cần cải thiện kịch bản: Bật kiểm tra va chạm tường khi spawn xe buýt, loại bỏ lặp lại đoạn đường tường bê tông, áp dụng bộ lọc hậu xử lý loại nhãn `visibility < 0.15` và tăng hiệu ứng mưa/sương.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt vuông góc 90° phi thực tế, gây lỗi vật lý/xuyên vật thể (clipping) và spawn sai bối cảnh:** Cả 30/30 ảnh đều đặt xe buýt chắn vuông góc ngang đường, dẫn tới hàng loạt lỗi nặng như thân cây đâm xuyên thân xe (`02`), cột hầm cắt đôi xe buýt (`24`), đầu/đuôi xe đâm xuyên tường hoặc trụ cầu (`13`, `20`, `27`, `30`), bánh xe trèo/lún lên vỉa hè và bãi cỏ (`04`, `05`, `09`, `10`, `14`, `15`, `18`, `23`), hẫng bánh lơ lửng (`01`), thậm chí 4/30 ảnh bị spawn vào hầm chui/cửa hầm (`08`, `22`, `24`, `27`) làm mất hoàn toàn điều kiện đêm mưa ngoài trời.
  2. **Thiếu đa dạng nghiêm trọng về đối tượng, mật độ giao thông và lặp nền cảnh:** 30/30 ảnh đều lặp lại đúng **1 model người đi bộ duy nhất** mặc đồ nâu vàng (`person #3`) với `visibility = 1.00` (không hề có ca người đi bộ bị xe buýt che khuất một phần); chỉ 2/30 ảnh có người thứ hai (`16`, `28`) và đều đứng lộ thiên trên vỉa hè; 21/30 ảnh hoàn toàn vắng bóng ô tô khác (không đạt mật độ mục tiêu 40 xe / 20 người); nhiều góc đường trong Town03 bị lặp đi lặp lại dày đặc (đoạn tường bê tông xuất hiện tới 6 lần ở `02, 04, 13, 14, 15, 30`; dưới cầu thép ở `20, 23, 26`; tường gạch ở `11, 17`; chung cư be ở `12, 28`).
  3. **Hiệu ứng thời tiết "đêm mưa" chưa đạt và tồn tại nhãn nhiễu cực nhỏ:** Hầu hết ảnh chỉ có mặt đường bóng nhẹ (nhiều ảnh lộ ô vuông tiling texture như `11, 17, 26`), gần như không thấy hạt mưa rơi hay sương mù rõ rệt; một số ảnh quá sáng như ban ngày âm u (`09, 12, 23` có độ sáng trung bình 100–110). Về nhãn, dù mask/bbox của đối tượng lớn rất sát, có **8/30 ảnh chứa nhãn `car` bị che gần hết dưới gầm xe buýt hoặc quá xa** (`05` vis=0.01, `07` vis=0.18, `08` vis=0.03, `13` vis=0.03, `21` vis=0.00 / 6×2 px, `25` vis=0.00 / 3×3 px, `26` 9×4 px, `30` vis=0.09) cần lọc bỏ trước khi đưa vào huấn luyện.
- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần (`visibility` 0.3–0.7)** khi mới bước ló ra từ phía sau mũi hoặc đuôi xe buýt đang đỗ (đây là cốt lõi của tình huống nguy hiểm S-01 nhưng chưa xuất hiện trong lô).
  - **Đa dạng nhóm người tham gia giao thông:** trẻ em (thấp, dễ bị khuất hoàn toàn sau xe), người cao tuổi, người mặc áo mưa/cầm ô, người đi xe máy/xe đạp (đặc trưng giao thông Việt Nam).
  - **Điều kiện tầm nhìn khắc nghiệt thực sự:** mưa lớn thấy rõ vệt mưa & nước bắn, sương mù dày, và ngược sáng đèn pha/hoàng hôn chói mặt đường ướt.
  - **Bối cảnh đường phố đa dạng ngoài Town03:** ngõ hẹp khu dân cư, giờ tan tầm đông đúc nhiều phương tiện hỗn hợp, và xe buýt đỗ song song/tấp lề đúng luật giao thông thay vì xoay ngang 90°.
- Đề xuất kịch bản cho lần chạy sau:
  - **Bản đồ & vị trí spawn:** Mở rộng sang nhiều bản đồ (`Town01`, `Town03`, `Town05`, `Town10HD`), **loại bỏ toàn bộ waypoint trong hầm chui (`tunnel`) và dưới cầu hẹp**, giữ khoảng cách tối thiểu `>= 50 m` giữa các điểm chụp để tránh lặp nền.
  - **Đặt xe buýt & kiểm tra vật lý:** Bật `collision check` với mọi vật tĩnh (cây, tường, trụ cầu, chậu hoa) và kiểm tra cả 4 bánh nằm trong làn chạy xe (`lane_type == Driving`); đặt xe buýt đỗ song song lề phải hoặc góc rẽ tự nhiên `15°–30°` (tránh chắn vuông góc 90°), giữ khoảng cách ego–bus ổn định trong khoảng `10–15 m`.
  - **Ánh sáng & thời tiết:** Đa dạng hóa góc mặt trời từ `−10°` đến `−15°` (đêm tối thực sự có đèn đường/đèn pha), tăng `precipitation` lên `65–85`, `precipitation_deposits` lên `70–90`, `fog_density` lên `25–45` để thấy rõ mưa và sương.
  - **Người đi bộ & mật độ giao thông:** Random từ ít nhất 15–20 blueprint người đi bộ (bao gồm trẻ em, nhiều màu trang phục sáng/tối), thiết lập kịch bản người bước từ sau mũi/đuôi xe buýt ra lòng đường để tạo đủ mẫu che khuất (`visibility` 0.3–0.8); spawn xe chạy tự do tập trung trong bán kính `15–50 m` quanh ego-vehicle thay vì rải loãng toàn bản đồ.
  - **Hậu xử lý nhãn tự động:** Lọc bỏ mọi đối tượng có `visibility < 0.15` hoặc `min(width, height) < 15 px` hoặc `visible_pixels < 250` khỏi nhãn huấn luyện (hoặc chuyển sang cờ `ignore`).
