# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời xám đen, đèn đường yếu; bên trái là tòa nhà gạch đỏ, bên phải là nhà trắng. Xe buýt nằm ngang đường, người đi bộ đồ kaki bước ngang qua trước bánh trước và thấy toàn thân. Mặt đường chỉ hơi ẩm, không có vệt mưa hay giọt nước nào, và không thấy xe con nào. Đúng ý S-01 ở phần bus chắn ngang và người băng qua, nhưng sai ở phần mưa và xe khác.
- Nhận xét nhãn: bus [224,73,579,242] ôm sát thân xe kể cả gương; person [528,208,42,128] sát đầu và chân. 14 object (3 người, 11 xe) không có bbox, đúng vì hoàn toàn khuất. Không có vật nào thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa (42 lên khoảng 75) và độ ướt mặt đường để mưa nhìn thấy được; thêm một xe con chạy phía trước bus như S-01 yêu cầu.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá lát bên phải; cành thông ở góc trên trái đè lên cửa sổ và mái bus. Người đi bộ đồ kaki đứng sát bánh trước, gần tường, nên gần như bị ép giữa bus và tường. Mặt đường ẩm bóng nhưng không thấy mưa, không có xe nào khác. Bus rộng 659 px, chiếm khoảng 69% bề ngang ảnh.
- Nhận xét nhãn: bus [96,52,659,271] vis 0,938 (thấp vì cành thông che), box vẫn ôm trọn thân xe là đúng; person [620,207,48,145] sát. Có 39 object ẩn trong danh sách nhưng ảnh không thấy ai, nên số liệu mật độ không phản ánh nội dung ảnh.
- Cần cải thiện kịch bản: Không đặt cảnh sát tường vì người không còn chỗ để băng ngang; đổi khoảng cách bus thành 10–16 m ngẫu nhiên cho bus nhỏ lại, và chọn vị trí không có cây rủ che bus.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, có cột đèn và đèn giao thông ở xa, sương mỏng làm mờ nền. Đây là ảnh thấy rõ nhất hiệu ứng sương 12 và mặt đường ẩm. Bus nằm ngang giữa đường, người đi bộ băng qua trước bus và hoàn toàn thấy. Đường rộng và vắng, không có xe nào trong khung.
- Nhận xét nhãn: bus [133,75,569,240] vis 0,987; person [394,210,40,120] sát. Chỉ 5 xe ẩn, đều đúng là không thấy. Nhãn tốt, không thiếu.
- Cần cải thiện kịch bản: Giữ làm ảnh nền sạch nhưng thêm xe con đi chậm phía trước; vẫn cần mưa nhìn thấy được vì ảnh này chỉ có sương.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây lớn ở bên trái che một phần bus; người đi bộ đứng sát thân cây và bánh sau bus trong bóng tối dưới tán. Xa bên phải có một xe đỏ bật đèn pha. Có sương nhẹ ở nền, tường xám và nhà ở xa. Đây là một trong số ít ảnh có xe nhìn thấy, và cũng là ảnh có che khuất do cây.
- Nhận xét nhãn: car #16 [774,227,129,39] vis 1,0 ôm sát xe đỏ; person [264,200,44,123] sát nhưng đứng sát cây và bus nên khá khó tách bằng mắt; bus vis 0,926 vì cây che một phần. 34 object ẩn.
- Cần cải thiện kịch bản: Giữ làm ca hard case (cây che). Bổ sung thêm frame người đã ló ra một nửa từ sau bus hoặc sau cây, vì hiện tại người luôn thấy trọn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus lớn nhất khung (rộng 713 px, sát mép trái khoảng 20 px); bên phải có vỉa hè gạch đỏ và chậu hoa. Người đi bộ đứng giữa đường trước bus, nhìn rõ toàn thân. Ánh sáng tối xám, mặt đường hơi ẩm, không có mưa và không có xe.
- Nhận xét nhãn: person [409,205,46,156] sát. car #4 [444,295,77,5] có vis 0,012, diện tích 385 px², chỉ là một vệt mỏng 5 px dưới gầm bus ngay chân người, đây là nhãn rác cần lọc (dưới 20×20 và vis dưới 0,3). bus [20,25,713,316] sát.
- Cần cải thiện kịch bản: Lùi bus xa hơn để bus không chiếm 74% bề ngang và không sát mép khung; áp dụng lọc min_visible 0,3 và diện tích tối thiểu 400 px² để bỏ nhãn dạng vệt dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường rộng ban đêm, nền là nhà mái đỏ và tường rào bên trái; vạch trắng đứt đoạn, mặt đường hơi bóng. Người đi bộ đi ngang trước bus, thấy toàn thân. Không có xe nào khác, không có mưa.
- Nhận xét nhãn: bus [180,69,628,255] vis 0,985; person [560,208,44,138] sát; 10 object ẩn. Nhãn tốt, không có vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bố cục gần giống ảnh 01 và 03 (bus nằm ngang vuông góc, người đi song song với bus). Nên xoay bus chéo 20–30° và cho người đi chéo hướng, không chỉ đi ngang.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bên trái có vỉa hè và một sedan xanh đậm đỗ sát mép khung; bên phải là tòa nhà gạch đỏ. Người đi bộ băng qua trước bus. Có vài vệt đèn đỏ phản chiếu dưới gầm bus (đèn hậu của xe khuất). Không thấy mưa, chỉ thấy mặt đường hơi bóng.
- Nhận xét nhãn: car #12 [0,233,207,71] vis 0,935 sát nhưng chạm biên trái nên cần cờ truncated. car #7 [428,283,82,18] vis 0,183 chỉ là phần thấy được qua gầm bus, cao 18 px, nên lọc. person [500,211,38,119] sát.
- Cần cải thiện kịch bản: Giữ làm mẫu có xe đỗ ven đường; đánh dấu truncated cho xe bị cắt mép khung; bổ sung xe con đang chạy phía trước bus.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đây là cảnh trong hầm/gầm cầu: tường gạch trắng sáng bên phải, trụ bê tông lớn bên trái, đèn huỳnh quang trên trần. Không thấy bầu trời nên không có tín hiệu chập tối hay mưa; mặt đường ướt bóng phản chiếu đèn. Người đi bộ đứng sát trụ ở bánh sau bus. Cảnh này sai hẳn kịch bản S-01.
- Nhận xét nhãn: car #2 [240,286,38,9] vis 0,031, diện tích 342 px², chỉ là một vệt dưới gầm bus, cần lọc. person [272,208,49,138] và bus [190,68,606,260] sát. 18 object ẩn.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm và gầm cầu khỏi S-01 (kiểm tra có thấy trời bằng raycast), hoặc tách thành một kịch bản hầm riêng. Ảnh hầm này không nên nằm trong lô mưa chập tối.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngã tư có nhà trắng cao tầng nhiều máy lạnh bên phải; người đi bộ băng qua trước bus theo hướng chéo nhẹ, thấy toàn thân. Mặt đường ướt nhẹ có ánh đèn đường; đường trống, không có xe con và không thấy mưa.
- Nhận xét nhãn: bus [107,52,614,275] vis 0,988; person [506,209,43,133] sát; 6 object ẩn. Nhãn đúng, không thiếu.
- Cần cải thiện kịch bản: Thêm xe con phía trước và người thứ hai khuất sau bus. Ảnh này dùng được làm mẫu đầu vào, nhưng cần có mưa nhìn thấy thì mới đạt S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư, đường cong, nhà gỗ và bãi cỏ xanh bên phải, hàng cây phía sau. Người đi bộ ở gần đuôi bus bên trái, đang đi gần bánh sau. Ánh sáng đèn đường yếu; không thấy mưa và không có xe.
- Nhận xét nhãn: bus [122,67,604,255] vis 0,98; person [318,210,45,129] sát; 3 object ẩn. Nhãn tốt.
- Cần cải thiện kịch bản: Cảnh dân cư gần với bối cảnh đường nhỏ nhất trong lô, nên giữ; thêm 1–2 xe con đỗ ven đường cho giống khu dân cư thật.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, hàng rào gạch bên phải, cây thu vàng, cột đèn sát mép khung bên trái. Người đứng gần đầu bus. Mờ nhẹ ở nền, đường vắng, không có xe và không có mưa.
- Nhận xét nhãn: person [479,212,38,115] sát và nhỏ (cao 115 px); bus [157,78,544,239] vis 0,989; 1 xe ẩn. Nhãn tốt.
- Cần cải thiện kịch bản: Tăng biến thiên khoảng cách người–camera: người luôn cao 113–163 px nên mô hình học thiếu ca người ở xa; đặt người ở 20–30 m phía trước bus.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus sát mép trái (x bắt đầu từ 46 px) và rộng 680 px, chiếm 71% bề ngang. Bên phải là dãy nhà có ban công và gara. Người đi bộ đứng ngay bánh sau trái, chồng lên bánh xe nhưng vẫn thấy toàn thân. Không thấy mưa, không có xe khác.
- Nhận xét nhãn: person [242,204,52,146] sát; bus [46,32,680,302] sát; vì người chồng lên bánh bus nên hai mask kề nhau ở ranh giới, cần kiểm tra mask khi huấn luyện segmentation. 34 object ẩn.
- Cần cải thiện kịch bản: Lùi bus để thấy toàn bộ xe và có khoảng trống hai bên; thêm frame người ló ra từ sau bus thay vì luôn ở trước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải có một đốm sáng trắng cháy sáng (có vẻ do đèn pha hoặc đèn đường), nhìn không tự nhiên. Người đi bộ băng qua trước đầu bus. Sau bus có xe lấp ló: một xe nhỏ ở mép trái bus và vệt dưới gầm bus. Không thấy mưa.
- Nhận xét nhãn: car #17 [222,235,23,29] vis 0,265 (xe thật, nhưng quá nhỏ và bị che nhiều, nên lọc hoặc giữ làm hard case có occluded); car #2 [256,284,80,6] vis 0,028 là vệt dưới gầm, nhãn rác. person [513,221,36,113] sát. 24 object ẩn.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha để tránh chói trắng, và tránh đặt bus sát tường. Quyết định lọc xe vis dưới 0,3 phải thống nhất cả lô.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tường đá xám phía sau, cột đèn bên trái, một xe thể thao đỏ ở bên phải. Người đi bộ băng qua ngay trước bánh trước bus, thấy toàn thân. Đây là một trong số rất ít ảnh có xe rõ ràng; không thấy mưa.
- Nhận xét nhãn: car #14 [779,227,181,59] vis 0,968 sát nhưng chạm biên phải (x+w = 960), cần cờ truncated. person [354,208,48,140] sát; bus [130,66,615,263]. 30 object ẩn.
- Cần cải thiện kịch bản: Dùng làm mẫu xe con. Tuy nhiên xe đỏ ở bên phải chứ không phải phía trước bus như S-01; sửa vị trí spawn xe dẫn đầu.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá sát bên phải, đường có vạch vàng ẩm; người đi bộ ở sát mũi bus và mép tường, tức là bị kẹp giữa bus và tường, không còn chỗ băng ngang. Đèn đường sáng, không thấy mưa và không có xe.
- Nhận xét nhãn: person [650,211,38,122] sát; bus [175,86,564,230]. Danh sách có 41 object ẩn (11 người, 30 xe) nhưng ảnh không thấy ai, nên mật độ trên giấy không đồng nghĩa với mật độ nhìn thấy.
- Cần cải thiện kịch bản: Chọn vị trí đặt bus ở đoạn đường rộng, có nhiều xe và người hơn, không sát tường; kiểm tra mật độ theo số vật nhìn thấy chứ không chỉ theo số actor.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh duy nhất cùng với ảnh 28 có hơn một người thấy được: ngoài người đi bộ chính (đồ kaki) còn một phụ nữ áo xanh lá, quần đen đứng trên vỉa hè bên phải bus. Có ghế đá, bụi cây và nhà gạch bên trái. Mặt đường bóng ướt nhẹ, không thấy mưa, không có xe.
- Nhận xét nhãn: person #3 [604,207,48,145] và #7 [759,187,53,187] đều sát; #7 cao hơn vì gần camera hơn. 4 object ẩn; không thiếu nhãn.
- Cần cải thiện kịch bản: Đây là kiểu cần nhân lên: ít nhất 1/3 frame có người thứ hai; nhưng người thứ hai nên đang di chuyển và có frame người ló ra từ sau bus, không chỉ đứng ngoài vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ ở gần bánh sau trái của bus, đang đi ngang qua. Đường có vạch vàng đôi, tường gạch và bãi cỏ bên phải, sương nhẹ; không thấy mưa, không có xe. Bus cao tới 298 px, chiếm khá nhiều khung vì camera đặt gần.
- Nhận xét nhãn: person [278,206,53,148] sát; bus [139,39,656,298] sát. Người chồng lên bánh bus nên mask hai vật kề nhau. 1 xe ẩn.
- Cần cải thiện kịch bản: Bus quá gần camera; đặt khoảng cách thay đổi trong 10–18 m thay vì luôn gần như nhau; thêm xe con phía trước.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Mặt đường ướt bóng, phản chiếu đèn và có mũi tên chỉ hướng, đây là ảnh mặt ướt rõ nhất lô cùng với ảnh 21. Bên phải là hàng rào trắng, bụi cây và cây to. Người đi bộ băng ngang trước bus, thấy toàn thân; vẫn không có giọt mưa hay vệt mưa, và không có xe.
- Nhận xét nhãn: person [530,205,52,163] sát và là người cao nhất lô (163 px); bus [102,46,726,292] vis 0,986, rộng 726 px (76% khung). 26 object ẩn.
- Cần cải thiện kịch bản: Giữ cảnh mặt ướt nhưng thêm hiệu ứng mưa đang rơi; bus chiếm tới 76% bề ngang, nên lùi lại.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn giao thông đỏ, nhà gạch đỏ sáng đèn ở nền, vạch dừng rõ. Người đi bộ băng qua ở đuôi bus. Đèn đỏ nhưng không có xe nào đứng chờ, đường trống hoàn toàn, thiếu thực tế. Không thấy mưa.
- Nhận xét nhãn: person [501,210,27,126] hẹp nhất lô (27 px vì người nhìn nghiêng) nhưng vẫn sát; bus [215,80,582,237]; 4 xe ẩn. Nhãn đúng.
- Cần cải thiện kịch bản: Cảnh có đèn đỏ thì cần có xe dừng chờ; chỉnh Traffic Manager để xe tuân thủ đèn và có xe xếp hàng, đồng thời thêm mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu vượt/đường trên cao: trụ bê tông, hậu cảnh lộn xộn gồm nhà nhiều màu, bậc gạch đỏ và vật tròn xám; ánh sáng vàng dưới cầu chứ không phải ánh chập tối. Người đi bộ ở gần bánh sau bus. Mặt đường ẩm, không thấy mưa, không có xe.
- Nhận xét nhãn: person [583,209,41,128] sát; bus [150,63,594,258] vis 0,986. 14 object ẩn.
- Cần cải thiện kịch bản: Hậu cảnh dưới cầu làm lô lệch khỏi ngoài trời; loại hoặc gắn nhãn riêng nhóm gầm cầu (ảnh 20, 23, 26), và chỉ chọn điểm spawn có thấy trời.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Mặt đường ẩm có phản chiếu, sương nhẹ; đèn giao thông đỏ ở xa. Người đi bộ băng qua giữa đường trước bus. Phía sau bus bên trái có một sedan tối chỉ thấy nửa trước, nửa sau bị bus che. Không thấy mưa.
- Nhận xét nhãn: car #4 [49,234,129,77] vis 0,58 sát phần thấy, đây là ca xe bị bus che rất tốt và nên giữ. car #2 [307,294,6,2] vis 0,001 (9 px) là nhãn rác, cần lọc. person [255,206,54,154] sát; bus [161,60,687,271].
- Cần cải thiện kịch bản: Giữ ảnh; thêm nhiều frame có xe lấp ló sau bus; lọc các nhãn vẻ xe nhỏ như #2.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm: trụ bê tông bên trái che đuôi bus (vis 0,862), tường gạch trắng và đèn huỳnh quang bên phải, ánh sáng trắng nhân tạo; không có bầu trời. Người đi bộ ở gần bánh trước bus. Không giống chập tối mưa của S-01.
- Nhận xét nhãn: bus [230,74,552,249] chỉ ôm phần thấy sau trụ nên đúng; person [574,208,44,137] sát. 19 object ẩn.
- Cần cải thiện kịch bản: Cùng với ảnh 08 và 24, đây là nhóm hầm (3/30 ảnh) cần loại khỏi S-01 hoặc tách thành kịch bản riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới giàn thép vàng, bên phải là tòa nhà gạch đỏ, bên trái có ghế đá và bụi cây. Ảnh sáng và đều hơn hẳn các ảnh ngoài trời khác, tông màu gần ban ngày, không giống chập tối mưa; có vẻ do đèn dưới gầm cầu. Người đi bộ ở giữa đường trước bus, không có xe, không thấy mưa.
- Nhận xét nhãn: person [485,206,49,153] sát; bus [159,51,683,282]; 1 xe ẩn. Ở mép phải có một vật tối cắt ngang khung nhưng không thuộc ba lớp nên không cần nhãn.
- Cần cải thiện kịch bản: Ảnh này lệch hẳn về độ sáng; kiểm tra lại thông số mặt trời và đèn đường, và loại điểm spawn dưới giàn cầu khỏi S-01.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm/gara: một trụ bê tông lớn chắn giữa thân bus (bus chỉ còn 66% pixel nhìn thấy). Người đi bộ đứng sát chân trụ và rất tối, gần như chìm vào bóng; mặt đường phía trước tối đen, đèn huỳnh quang trắng trên trần. Không phải cảnh chập tối mưa.
- Nhận xét nhãn: bus [109,59,628,274] vis 0,66, là một box chung cho hai nửa bus bị trụ tách ra, đúng theo instance. person [304,207,53,150] vis 1,0 và đúng, nhưng tương phản thấp nên là ca khó với mô hình.
- Cần cải thiện kịch bản: Loại ảnh hầm khỏi S-01. Nếu muốn giữ ca bị trụ che thì làm riêng một kịch bản có ánh sáng đủ để thấy người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vòng xoay có vạch sang đường rất rõ ở tiền cảnh. Đây là ảnh tối nhất lô, bus gần như đen, độ tương phản thấp, gần nhất với chập tối; có một xe đỏ bật đèn pha ở phía sau bus bên phải. Người đi bộ ở gần đầu bus nhưng không đứng trên vạch sang đường. Không thấy mưa.
- Nhận xét nhãn: car #6 [664,235,57,36] vis 0,457 sát phần thấy, giữ được; car #2 [294,283,3,3] vis 0,002 (7 px) là nhãn rác. person [538,211,33,117] sát; bus [145,69,547,248].
- Cần cải thiện kịch bản: Giữ làm mẫu tối; cho người đi trên vạch sang đường thật để cảnh hợp lý; thêm đèn xe để bus không chìm vào nền.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn thép/gỗ vàng, đường ẩm, hậu cảnh lộn xộn. Người đi bộ băng qua trước bus. Phía trái xa có một xe cực nhỏ. Không thấy mưa.
- Nhận xét nhãn: car #4 [113,230,9,4] chỉ 27 px, nhỏ hơn nhiều so với ngưỡng 20×20 nên phải lọc dù vis 1,0. person [482,209,48,146] sát; bus [211,52,654,279].
- Cần cải thiện kịch bản: Loại hoặc gắn nhãn nhóm gầm cầu; đặt bus gần xe khác để có xe cỡ trung bình thay vì xe quá nhỏ ở xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Nửa trái khung là một bức tường đen đổ bóng, bus đỗ sát tường nên đuôi bus bị che (vis 0,797); bên phải là tường đá sáng. Người đi bộ ở đuôi bus trong vùng tối, gần như không thấy bằng mắt. Không có xe, không thấy mưa.
- Nhận xét nhãn: person [383,209,29,131] vis 1,0, hẹp và nằm trong vùng tối; nhãn đúng nhưng ca rất khó. bus [342,78,492,243] ôm phần thấy. 12 object ẩn.
- Cần cải thiện kịch bản: Tránh đặt bus sát tường cao đổ bóng; nếu muốn ca thiếu sáng thì làm có chủ đích, đảm bảo người có ít nhất một phần được chiếu sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư rộng, tòa nhà bên phải nhiều cửa sổ sáng đèn. Có hai người: người chính đồ kaki ở đầu bus và một người mặc đồ tối đứng xa bên phải. Đường trống, không xe, không thấy mưa.
- Nhận xét nhãn: person #3 [665,206,53,152] và #29 [904,207,40,92] đều sát; #29 nhỏ nhưng vis 0,999 nên nên giữ. bus [97,61,670,274]. 35 object ẩn.
- Cần cải thiện kịch bản: Người thứ hai đứng xa, không tương tác; cần thêm người đang đi và người khuất sau bus.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông, cột đèn đứng ngay trước mũi bus che một phần đầu xe. Người đi bộ băng qua trước bus. Có ánh đỏ nhỏ dưới gầm bus, có vẻ là đèn hậu xe khuất. Mặt đường hơi ẩm, không thấy mưa.
- Nhận xét nhãn: person [404,209,40,131] sát; bus [227,75,598,245] vis 0,982 (cột đèn che đầu xe, box ôm xuyên qua cột là đúng). Không có nhãn xe dù có ánh đỏ, hợp lý vì xe khuất hoàn toàn. 10 object ẩn.
- Cần cải thiện kịch bản: Giữ làm ca có vật cản trước mũi bus; thêm mưa và xe con phía trước.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có đốm sáng trắng cháy sáng (đèn pha); cột đèn bên trái. Người đi bộ ở bánh trước bus, phía phải. Dưới gầm bus có hai ánh đỏ nhỏ, có vẻ là đèn hậu xe khuất. Không thấy mưa.
- Nhận xét nhãn: car #2 [295,278,81,11] vis 0,094 chỉ cao 11 px qua gầm bus, nhãn rác cần lọc. person [599,211,38,117] sát; bus [275,89,539,226]. 34 object ẩn.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha để tránh chói trắng; tránh cảnh sát tường; lọc nhãn xe dưới gầm bus.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa và ánh sáng không đạt S-01.** Không ảnh nào trong 30 ảnh thấy vệt mưa, giọt mưa hay giọt nước trên ống kính (rain 42 chỉ biểu hiện thành mặt đường hơi bóng ở một số ảnh như 03, 08, 18, 21; sương 12 thấy rõ nhất ở 03 và 21). 6/30 ảnh (20%) là cảnh trong hầm hoặc dưới gầm cầu (08, 22, 24 là hầm; 20, 23, 26 là gầm cầu), không thấy bầu trời, dùng đèn trần trắng hoặc vàng, riêng ảnh 23 sáng như ban ngày. Ảnh 24 và 27 còn có người chìm trong bóng tối.
  2. **Bố cục và người đi bộ lặp lại.** Bus nằm ngang vuông góc với camera ở 30/30 ảnh, chiếm 51–76% bề ngang (trung bình khoảng 63%). Người chính luôn là cùng một mẫu đồ kaki, cao 113–163 px, đỉnh box luôn ở y 200–221, và thấy trọn (visibility 0,999–1,0) ở 30/30 ảnh. Chỉ 2/30 ảnh (16 và 28) có người thứ hai thấy được. Khác với S-01, chưa có ảnh nào người bị bus che hoặc đang ló ra từ sau bus.
  3. **Giao thông thưa và nhiều nhãn rác.** Danh sách có 533 object nhưng chỉ 76 có bbox (30 bus, 32 người, 14 xe), tức khoảng 86% object không thấy trong ảnh. Chỉ 5/30 ảnh (04, 07, 14, 21, 25) có xe dùng được; 25/30 ảnh không có xe con nào hữu ích, nên "xe con phía trước" và "xe chạy tự do" của S-01 gần như không có. Trong 14 box xe có 9 box không nên dùng: 8 vệt dưới gầm bus hoặc quá nhỏ (05, 07, 08, 13 (hai box), 21, 25, 30) và 1 xe 9×4 px ở ảnh 26, đều dưới 20×20 px hoặc visibility dưới 0,3.
- Tình huống còn thiếu: (1) người ló ra một phần từ sau bus, đúng ca nguy hiểm mà S-01 nhắm tới; (2) xe con đi phía trước bus và xe đi ngược chiều, kể cả xe bị bus che một phần như ảnh 21; (3) nhiều người cùng lúc, người ở xa 20–30 m và người có dáng, màu áo khác nhau; (4) bus xoay chéo, bus ở khoảng cách khác nhau; (5) mưa thấy được, kèm phản chiếu đèn xe trên đường ướt; (6) ca che khuất trung bình (visibility 0,3–0,7), vì hiện chỉ có ảnh 21 và 25 là xe bị che vừa phải.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: rain 42 lên khoảng 75, bổ sung độ ướt mặt đường 80 và sương khoảng 20; giữ mặt trời −8° nhưng kiểm tra độ sáng trung bình của ảnh để loại ảnh quá tối hoặc quá sáng.
  - Điểm spawn: loại điểm trong hầm và dưới gầm cầu (kiểm tra có thấy trời bằng raycast) và điểm cách tường dưới 3 m; chỉ giữ một kịch bản hầm riêng nếu thật sự cần.
  - Bus: yaw ngẫu nhiên 70–110° thay vì luôn ngang, khoảng cách 8–18 m, và không để bus chiếm quá 60% bề ngang ảnh.
  - Người: dùng ít nhất 6 mẫu walker khác nhau; chạy 3 kiểu hành vi (băng ngang, ló ra từ sau bus ở mức 30–70% thân, đứng chờ), đặt người ở 8–30 m, 1–3 người mỗi frame.
  - Xe: một xe dẫn đầu cách 15–25 m, cho xe tuân thủ đèn tín hiệu và xếp hàng ở ngã tư; đo mật độ theo số vật thấy được mỗi frame (mục tiêu trung bình từ 2 xe trở lên), không chỉ theo số actor được spawn.
  - Nhãn: lọc diện tích tối thiểu 400 px² (20×20 ở 960×540) và visibility tối thiểu 0,3 cho person và car, thêm cờ truncated cho vật chạm biên ảnh, và giữ các ca che khuất 0,3–0,7 trong một tập riêng.
  - Lấy mẫu: chạy ít nhất 5 seed, mỗi seed lấy frame cách nhau đủ xa để không trùng cảnh, rồi kiểm tra tự động độ đa dạng (người, bus, hậu cảnh) trước khi chốt lô.