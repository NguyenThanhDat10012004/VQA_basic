# VQA_basic
### comment:
  + Đối với việc sử dụng 2 cách là: 
    + dùng cnn và lstm trong đó sử dụng cnn xử lí hình ảnh, lstm xử lí text (ver1)
    + dùng vittransformer để xử lí hình ảnh, roberta để xử lí text  (ver2) (có tiềm năng hơn ver1 vì độ chính xác trên tập val và tập test ổn hơn ver1 nhưng <70%)
    + sau khi đi qua 2 lớp encode image và encode text sẽ concat 2 feature này lại để đi qua 1 lớp classification(fc)
    => nhưng vấn đề ở đây nó sẽ chỉ xử lí rất nông ở ngữ cảnh của hình ảnh vì model chỉ đang học những câu hỏi rất cụ thể về hình ảnh ,
       nên nó sẽ không thể trả lời được với việc câu hỏi rất cần sự tư duy
  + Từ đó ta sẽ có giải pháp tốt hơn cho bài toán này đó là vlms (llava)
  + đối với giải pháp này ta sẽ tận dụng sức mạnh của mô hình ngôn ngữ lớn (llms) có thể hiểu đơn giản khi 1 tấm ảnh đưa vào model nó sẽ đi qua
    1 clipvit để extract ra các đặc trưng , các đặc trưng này sẽ đi qua 1 projection để mô hình có thể hiểu được nhiều thứ từ đặc trưng của tấm ảnh
    như màu sắc, không gian , ... , sau đó dựa vào lượng kiến thức mà llms đã học được từ rất nhiều văn bản nó sẽ kết hợp cùng đặc trưng vừa xử lí để đưa ra
    câu trả lời 1 cách phù hợp nhất. (bổ sung ở đây vì là mô hình clip đã được train qua rất nhiều dữ liệu, nên phần encode image, encode vector của nó sẽ có những độ khớp cao nếu phần text và phần image có độ liên quan tới nhau)
