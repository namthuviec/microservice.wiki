### **Đa luồng trong C#**
Đa luồng (Multithreading) trong C# giúp tăng hiệu suất bằng cách cho phép chạy nhiều tác vụ cùng lúc. Có nhiều cách để triển khai đa luồng, nhưng phổ biến nhất là sử dụng **Thread**, **Task**, và **async/await**.

#### **Cách triển khai đa luồng**
1. **Dùng Thread:**
   ```csharp
   using System;
   using System.Threading;

   class Program
   {
       static void Main()
       {
           Thread thread = new Thread(DoWork);
           thread.Start();
           Console.WriteLine("Main Thread Running");
       }

       static void DoWork()
       {
           Console.WriteLine("Worker Thread Running");
       }
   }
   ```
   - `Thread.Start()` kích hoạt một luồng mới.
   - Luồng chính và luồng phụ chạy song song.

2. **Dùng Task (cách hiện đại hơn):**
   ```csharp
   using System;
   using System.Threading.Tasks;

   class Program
   {
       static async Task Main()
       {
           Task task = Task.Run(() => DoWork());
           await task;
           Console.WriteLine("Task Completed");
       }

       static void DoWork()
       {
           Console.WriteLine("Doing work in a separate Task");
       }
   }
   ```
   - `Task.Run()` tạo và chạy một tác vụ bất đồng bộ.
   - `await task` đợi tác vụ hoàn thành trước khi tiếp tục.

---

### **Task Class trong C#**
Lớp `Task` là một phần của **Task Parallel Library (TPL)**, giúp lập trình bất đồng bộ dễ dàng hơn.

#### **Vai trò của Task:**
- Quản lý các công việc chạy đồng thời.
- Cho phép sử dụng `async/await` để cải thiện hiệu suất.
- Dễ dàng xử lý lỗi với `Task.Exception`.

#### **Ví dụ về Task với nhiều tác vụ:**
```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        Task<int> task = Task.Run(() => Sum(10));
        int result = await task;
        Console.WriteLine($"Sum: {result}");
    }

    static int Sum(int n)
    {
        int sum = 0;
        for (int i = 1; i <= n; i++)
            sum += i;
        return sum;
    }
}
```
- Task giúp xử lý tính toán bất đồng bộ mà không chặn luồng chính.

Bạn có muốn tìm hiểu sâu hơn về `async/await` không? 🚀
