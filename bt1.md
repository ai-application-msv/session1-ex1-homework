Đáp án lựa chọn: Phương án B



Phương án B là tối ưu nhất vì:



Rõ vai trò \& chuyên môn: Yêu cầu AI đóng vai trò vừa là Java Developer vừa là chuyên gia tài chính → đảm bảo hiểu đúng cả về kỹ thuật lẫn nghiệp vụ thuế.



Ngữ cảnh đầy đủ: Đưa ra chi tiết về giảm trừ gia cảnh, bảo hiểm bắt buộc, và biểu thuế lũy tiến → tránh mơ hồ.



Ràng buộc kỹ thuật: Quy định Java 17 và BigDecimal → loại bỏ nguy cơ sai số làm tròn khi tính tiền tệ.



Quy trình Chain-of-thought (CoT): Yêu cầu phân tích từng bước (xác định thu nhập chịu thuế → công thức từng bậc → dry-run → sinh code) → giúp AI suy luận tuần tự, giảm lỗi logic.



Cấu trúc 5 thành phần của Prompt:



Role: Java Developer + chuyên gia tài chính.



Task: Viết class Java tính thuế TNCN lũy tiến.



Constraints: Java 17, BigDecimal, biểu thuế cụ thể.



Process (CoT): Phân tích từng bước trước khi viết code.



Output: Mã nguồn Java hoàn chỉnh.



Nhược điểm của các phương án khác

Phương án A: Quá ngắn gọn, thiếu chi tiết về giảm trừ, bảo hiểm, kiểu dữ liệu. Nguy cơ AI viết code sai ranh giới bậc thuế hoặc dùng double gây sai số.



Phương án C: Tập trung vào hiệu năng (Stream API song song) thay vì tính chính xác. Với bài toán thuế, độ chính xác quan trọng hơn tốc độ. Nguy cơ bỏ qua giảm trừ hoặc sai logic khi song song hóa.



import java.math.BigDecimal;

import java.math.RoundingMode;



public class TaxCalculator {



&#x20;   // Các mức giảm trừ

&#x20;   private static final BigDecimal PERSONAL\_DEDUCTION = BigDecimal.valueOf(11\_000\_000);

&#x20;   private static final BigDecimal DEPENDENT\_DEDUCTION = BigDecimal.valueOf(4\_400\_000);

&#x20;   private static final BigDecimal INSURANCE\_RATE = BigDecimal.valueOf(0.105);



&#x20;   public static BigDecimal calculateTax(BigDecimal grossIncome, int dependents, boolean hasInsurance) {

&#x20;       // Tính bảo hiểm bắt buộc

&#x20;       BigDecimal insurance = hasInsurance ? grossIncome.multiply(INSURANCE\_RATE) : BigDecimal.ZERO;



&#x20;       // Thu nhập chịu thuế = Tổng thu nhập - giảm trừ bản thân - giảm trừ người phụ thuộc - bảo hiểm

&#x20;       BigDecimal taxableIncome = grossIncome

&#x20;               .subtract(PERSONAL\_DEDUCTION)

&#x20;               .subtract(DEPENDENT\_DEDUCTION.multiply(BigDecimal.valueOf(dependents)))

&#x20;               .subtract(insurance);



&#x20;       if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {

&#x20;           return BigDecimal.ZERO;

&#x20;       }



&#x20;       return calculateProgressiveTax(taxableIncome);

&#x20;   }



&#x20;   private static BigDecimal calculateProgressiveTax(BigDecimal taxableIncome) {

&#x20;       BigDecimal tax = BigDecimal.ZERO;



&#x20;       BigDecimal\[] brackets = {

&#x20;               BigDecimal.valueOf(5\_000\_000),

&#x20;               BigDecimal.valueOf(10\_000\_000),

&#x20;               BigDecimal.valueOf(18\_000\_000),

&#x20;               BigDecimal.valueOf(32\_000\_000),

&#x20;               BigDecimal.valueOf(52\_000\_000),

&#x20;               BigDecimal.valueOf(80\_000\_000)

&#x20;       };



&#x20;       BigDecimal\[] rates = {

&#x20;               BigDecimal.valueOf(0.05),

&#x20;               BigDecimal.valueOf(0.10),

&#x20;               BigDecimal.valueOf(0.15),

&#x20;               BigDecimal.valueOf(0.20),

&#x20;               BigDecimal.valueOf(0.25),

&#x20;               BigDecimal.valueOf(0.30),

&#x20;               BigDecimal.valueOf(0.35)

&#x20;       };



&#x20;       BigDecimal prevLimit = BigDecimal.ZERO;



&#x20;       for (int i = 0; i < brackets.length; i++) {

&#x20;           if (taxableIncome.compareTo(brackets\[i]) > 0) {

&#x20;               BigDecimal incomeInBracket = brackets\[i].subtract(prevLimit);

&#x20;               tax = tax.add(incomeInBracket.multiply(rates\[i]));

&#x20;               prevLimit = brackets\[i];

&#x20;           } else {

&#x20;               BigDecimal incomeInBracket = taxableIncome.subtract(prevLimit);

&#x20;               tax = tax.add(incomeInBracket.multiply(rates\[i]));

&#x20;               return tax.setScale(0, RoundingMode.HALF\_UP);

&#x20;           }

&#x20;       }



&#x20;       // Trên 80 triệu

&#x20;       BigDecimal incomeInBracket = taxableIncome.subtract(prevLimit);

&#x20;       tax = tax.add(incomeInBracket.multiply(rates\[rates.length - 1]));



&#x20;       return tax.setScale(0, RoundingMode.HALF\_UP);

&#x20;   }



&#x20;   public static void main(String\[] args) {

&#x20;       BigDecimal grossIncome = BigDecimal.valueOf(30\_000\_000);

&#x20;       int dependents = 1;

&#x20;       boolean hasInsurance = false;



&#x20;       BigDecimal tax = calculateTax(grossIncome, dependents, hasInsurance);

&#x20;       System.out.println("Thuế TNCN phải nộp: " + tax + " VND");

&#x20;   }

}



