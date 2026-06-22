1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt "Mã này bị lỗi gì?" quá ngắn và thiếu ngữ cảnh nên AI dễ chỉ tập trung vào các lỗi cú pháp, lỗi biên dịch hoặc các cảnh báo phổ biến. Trong trường hợp này, đoạn mã hoàn toàn biên dịch thành công và không phát sinh lỗi runtime nên AI có thể kết luận sai rằng chương trình hoạt động bình thường. Thực tế đây là một lỗi logic (Logic Error), cụ thể là vòng lặp bên trong khởi tạo j = i, khiến phần tử luôn được so sánh với chính nó. Vì điều kiện arr[i] == arr[j] luôn đúng ngay tại lần lặp đầu tiên (arr[0] == arr[0]), hàm sẽ trả về phần tử đầu tiên của mảng mà không thực sự kiểm tra sự trùng lặp. Nếu không cung cấp ca kiểm thử cụ thể, AI rất dễ bỏ qua lỗi biên này vì nhìn bề ngoài thuật toán có vẻ hợp lệ.

2. Prompt tối ưu mới thiết kế
Hãy đóng vai trò là một Code Auditor chuyên đánh giá chất lượng mã nguồn Java.

Nhiệm vụ của bạn là phân tích đoạn mã dưới đây để tìm lỗi logic, giải thích nguyên nhân gây lỗi và đề xuất giải pháp tối ưu hơn.

Mã nguồn:

public class DuplicateFinder {

public static Integer findDuplicate(int[] arr) {

    for (int i = 0; i < arr.length; i++) {

        for (int j = i; j < arr.length; j++) {

            if (arr[i] == arr[j]) {

                return arr[i];

            }

        }

    }

    return null;

}

}

Ca kiểm thử thực tế:

int[] arr = {1, 2, 3, 4};

Kết quả mong đợi:
null (không có phần tử trùng lặp)

Kết quả thực tế:
1

Yêu cầu:

Đóng vai trò Code Auditor.
Giải thích chính xác lỗi logic trong thuật toán.
Chỉ ra vì sao ca kiểm thử trên cho kết quả sai.
Đánh giá độ phức tạp của giải pháp hiện tại.
Viết lại thuật toán bằng HashSet để giảm độ phức tạp từ O(N²) xuống O(N).
Giữ nguyên kiểu dữ liệu đầu vào và đầu ra.
Trả về mã nguồn Java hoàn chỉnh trong khối code markdown.

3. Mã nguồn Java đã sửa bằng HashSet
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            if (seen.contains(num)) {
                return num;
            }
            seen.add(num);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        System.out.println(findDuplicate(arr1)); // null

        int[] arr2 = {1, 2, 3, 2, 5};
        System.out.println(findDuplicate(arr2)); // 2
    }
}
