Trong C#, xử lý ngoại lệ (exception handling) được thực hiện thông qua các khối **try-catch-finally** để quản lý lỗi hoặc các tình huống không mong muốn xảy ra trong chương trình. Dưới đây là giải thích và ví dụ về từng phần:

---

### **1. Try-Catch-Finally Là Gì?**
- **`try`**: Chứa đoạn mã có thể gây ra ngoại lệ. Đây là nơi bạn đặt các đoạn mã cần được kiểm soát để đảm bảo chương trình không bị gián đoạn.
- **`catch`**: Được sử dụng để bắt ngoại lệ khi nó xảy ra. Bạn có thể xử lý hoặc log lỗi tại đây.
- **`finally`**: Một khối tùy chọn được thực thi bất kể ngoại lệ có xảy ra hay không. Nó thường được sử dụng để dọn dẹp tài nguyên (như đóng file, kết nối database, v.v.).

---

### **2. Ví Dụ Xử Lý Ngoại Lệ**
Dưới đây là một ví dụ minh họa cách sử dụng try-catch-finally:

```csharp
using System;

class Program
{
    static void Main()
    {
        try
        {
            // Khối try chứa đoạn mã có thể gây ra ngoại lệ
            int[] numbers = { 1, 2, 3 };
            Console.WriteLine(numbers[5]); // Gây ra ngoại lệ: IndexOutOfRangeException
        }
        catch (IndexOutOfRangeException ex)
        {
            // Khối catch xử lý ngoại lệ
            Console.WriteLine($"Lỗi: {ex.Message}");
        }
        finally
        {
            // Khối finally được thực thi bất kể ngoại lệ có xảy ra hay không
            Console.WriteLine("Chương trình đã xử lý xong.");
        }
    }
}
```

---

### **3. Công Dụng của Try-Catch-Finally**
- **Bảo vệ chương trình:** Ngăn chương trình bị crash khi có lỗi không mong muốn.
- **Cung cấp xử lý linh hoạt:** Cho phép bạn xử lý lỗi dựa trên loại ngoại lệ cụ thể.
- **Dọn dẹp tài nguyên:** Đảm bảo tài nguyên như file, kết nối mạng hoặc cơ sở dữ liệu được giải phóng, ngay cả khi có ngoại lệ xảy ra.

---

Bạn thấy phần này hữu ích chứ? Nếu cần thêm ví dụ hoặc giải thích chi tiết, cứ chia sẻ nhé! 😊
