1. Phân tích lý do Prompt thô thất bại

Prompt "Code này có chạy được không?" thất bại vì không áp dụng cấu trúc 5 thành phần (Role – Goal – Context – Constraint – Format).

Thiếu Role: Không yêu cầu AI đóng vai QA/Tester nên AI chỉ kiểm tra cú pháp thay vì phân tích lỗi logic.
Thiếu Goal: Chỉ hỏi "có chạy được không", không yêu cầu tìm lỗi biên (Edge Cases), đánh giá độ ổn định hay đề xuất cách sửa.
Thiếu Context: Không mô tả đây là hàm tính trung bình cần xử lý dữ liệu null hoặc danh sách rỗng, nên AI không tập trung vào các trường hợp này.
Thiếu Constraint: Không yêu cầu chỉ ra Exception, sửa mã nguồn hoặc tạo JUnit test nên AI chỉ trả lời ở mức bề mặt.
Thiếu Format: Không quy định cấu trúc đầu ra nên phản hồi thiếu tính hệ thống và không hỗ trợ kiểm thử.


2. Prompt tối ưu

Role: Bạn là một Chuyên gia Kiểm thử phần mềm (Senior QA/Tester) và Java Code Reviewer.

Goal: Hãy phân tích đoạn mã Java dưới đây để tìm các lỗi logic, đặc biệt là các trường hợp biên (Edge Cases) có thể làm chương trình bị lỗi hoặc sập.

Context: Đây là hàm tính giá trị trung bình của một List<Integer>. Hiện tại chương trình có thể gặp lỗi khi numbers == null hoặc numbers.isEmpty().

Constraint:

Chỉ rõ từng lỗi và Exception có thể xảy ra.
Giải thích nguyên nhân gây lỗi.
Sinh lại mã nguồn Java đã sửa hoàn chỉnh.
Xử lý đầy đủ trường hợp null và danh sách rỗng bằng IllegalArgumentException.
Sinh JUnit 5 test case kiểm thử các trường hợp:
Danh sách bình thường.
Danh sách chỉ có một phần tử.
Danh sách rỗng.
Danh sách null.

Format:

Danh sách lỗi tìm được.
Giải thích nguyên nhân.
Code Java đã sửa.
Mã nguồn JUnit 5 test case.
Kết luận ngắn về tính ổn định của phiên bản mới.

Đoạn code cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}


V. Phiên bản Product-Level

Đây mới là phiên bản mình sẽ approve trong doanh nghiệp.

import java.util.List;
import java.util.Objects;

public final class AverageCalculator {

    private AverageCalculator() {
        // Prevent instantiation
    }

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách không được null.");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được rỗng.");
        }

        long sum = 0;

        for (Integer number : numbers) {

            if (number == null) {
                throw new IllegalArgumentException(
                        "Danh sách không được chứa phần tử null."
                );
            }

            sum += number;
        }

        return (double) sum / numbers.size();
    }
}

Ưu điểm

✔ immutable

✔ chống overflow

✔ chống null element

✔ clean code

✔ production ready