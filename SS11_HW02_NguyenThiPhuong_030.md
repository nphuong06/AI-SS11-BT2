## **1\. Phân tích lỗ hổng của Prompt thô sơ hiện tại**

* **Thiếu vai trò (Role):** Không xác định rõ AI cần đóng vai trò gì (ví dụ: Senior Java Developer).  
* **Thiếu ngữ cảnh (Context):** Không gắn với hệ thống nghiệp vụ (E-commerce, chiết khấu, voucher).  
* **Thiếu ràng buộc (Constraints):** Không yêu cầu chuẩn Javadoc, không map biến vô nghĩa sang ngôn ngữ nghiệp vụ.  
* **Thiếu định dạng (Format):** Không quy định output phải là code block Java, dẫn đến AI trả lời lan man.  
* **Hệ quả:** AI sinh ra giải thích chung chung, không khớp với ngôn ngữ nghiệp vụ, dễ gây **ảo tưởng (hallucination)** và khó bảo trì.

## **2\. Prompt tối ưu mới**

**Prompt đề xuất:**

Mã

Đóng vai Senior Java Developer.  

Nhiệm vụ: Giải thích logic hàm \`cD\` và bổ sung Javadoc \+ comment inline.  

Ngữ cảnh: Hệ thống E-commerce, hàm tính toán chiết khấu. Các biến cần map:  

\- b=1 → Silver customer  

\- b=2 → Gold customer  

\- c → voucher freeship


Ràng buộc:  

\- Dùng ngôn ngữ Java.  

\- Sinh Javadoc chuẩn cho hàm và các tham số.  

\- Thêm comment chi tiết cho các dòng phức tạp, giải thích rõ nghiệp vụ.


Định dạng:  

\- Chỉ trả về mã nguồn Java trong một code block.  

\- Không thêm giải thích ngoài code.


## **3\. Kết quả chạy thử (ví dụ AI sinh ra)**

/\*\*

 \* Calculates the discount amount for an order based on customer membership

 \* level and free shipping voucher status.

 \*

 \* \<p\>Business rules:

 \* \<ul\>

 \*     \<li\>Silver customer (b \= 1): receives a 5% discount.\</li\>

 \*     \<li\>Gold customer (b \= 2): receives a 10% discount.\</li\>

 \*     \<li\>If the customer has a free shipping voucher, an additional fixed

 \*         discount is applied to represent the shipping fee reduction.\</li\>

 \*     \<li\>Customers with other membership levels do not receive a membership

 \*         discount.\</li\>

 \* \</ul\>

 \*

 \* @param orderAmount total order amount before discount

 \* @param b customer membership level

 \*          \<ul\>

 \*              \<li\>1 \= Silver customer\</li\>

 \*              \<li\>2 \= Gold customer\</li\>

 \*              \<li\>Other values \= No membership discount\</li\>

 \*          \</ul\>

 \* @param c indicates whether the customer owns a free shipping voucher

 \*          ({@code true} \= has voucher, {@code false} \= no voucher)

 \* @return total discount amount to be applied to the order

 \*/

public static double cD(double orderAmount, int b, boolean c) {

    double discount \= 0.0;

    // Apply membership discount based on customer tier.

    if (b \== 1\) {

        // Silver customer:

        // Eligible for a 5% discount on the order value.

        discount \+= orderAmount \* 0.05;

    } else if (b \== 2\) {

        // Gold customer:

        // Eligible for a higher 10% discount on the order value.

        discount \+= orderAmount \* 0.10;

    }

    // Apply additional discount when the customer has a free shipping voucher.

    // The fixed value represents the shipping fee waived by the system.

    if (c) {

        discount \+= 30000;

    }

    // Return the total discount accumulated from all applicable promotions.

    return discount;

}