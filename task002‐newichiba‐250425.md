Bạn muốn đếm số lượt xem của một sản phẩm nhưng chỉ tính mỗi địa chỉ IP một lần trong vòng 10 phút? Dưới đây là cách bạn có thể làm điều này trong PostgreSQL:

### 1. **Tạo bảng lưu lượt xem**
Trước tiên, bạn cần lưu dữ liệu về các lượt xem:

```sql
CREATE TABLE product_views (
    id SERIAL PRIMARY KEY,
    product_id INT NOT NULL,
    user_ip TEXT NOT NULL,
    user_agent TEXT NULL,
    view_time TIMESTAMP DEFAULT (CURRENT_TIMESTAMP AT TIME ZONE 'UTC')
);
```

### 2. **Thêm lượt xem**
Khi có một lượt xem mới, bạn cần kiểm tra xem trong 10 phút qua địa chỉ IP đó đã truy cập chưa:

```sql
INSERT INTO product_views (product_id, user_ip, view_time)
SELECT 1, '192.168.1.1', NOW()
WHERE NOT EXISTS (
    SELECT 1 FROM product_views 
    WHERE product_id = 1 
    AND user_ip = '192.168.1.1'
    AND view_time > NOW() - INTERVAL '10 minutes'
);
```

Bạn muốn lưu dữ liệu theo **giờ UTC** và kiểm tra **trong vòng 7 ngày** thay vì 10 phút? Nếu đúng vậy, bạn có thể sửa câu lệnh SQL để phù hợp với điều kiện mới:

### ✅ Cập nhật thời gian **UTC**
PostgreSQL hỗ trợ **`CURRENT_TIMESTAMP AT TIME ZONE 'UTC'`** để lấy thời gian hiện tại theo UTC.

```sql
INSERT INTO product_views (product_id, user_ip, view_time)
SELECT 1, '192.168.1.1', CURRENT_TIMESTAMP AT TIME ZONE 'UTC'
WHERE NOT EXISTS (
    SELECT 1 FROM product_views 
    WHERE product_id = 1 
    AND user_ip = '192.168.1.1'
    AND view_time > CURRENT_TIMESTAMP AT TIME ZONE 'UTC' - INTERVAL '7 days'
);
```

### 🚀 Giải thích:
- `CURRENT_TIMESTAMP AT TIME ZONE 'UTC'`: Đảm bảo thời gian lưu là **giờ UTC**.
- `INTERVAL '7 days'`: Kiểm tra nếu địa chỉ IP đã truy cập trong vòng **7 ngày**, không phải 10 phút nữa.

### 3. **Lấy tổng số lượt xem**
Để tính tổng lượt xem hợp lệ:

```sql
SELECT product_id, COUNT(*) AS total_views
FROM product_views
GROUP BY product_id;
```

### 4. **Tạo job trong `pgAgent` để làm sạch dữ liệu**
Bạn có thể chạy một job định kỳ để xóa dữ liệu cũ nếu cần:

```sql
DELETE FROM product_views WHERE view_time < NOW() - INTERVAL '1 day';
```

### 5. Create stored procedure

In PostgreSQL, you can create a **stored procedure** using `CREATE PROCEDURE`. Unlike functions, procedures allow **transaction control**, meaning you can use `COMMIT` and `ROLLBACK`. Here's a basic example:

### 🔹 **Example: Stored Procedure to Insert a Product View**
This procedure will insert a view record **only if the IP hasn't viewed the product in the last 7 days**.

```sql
CREATE PROCEDURE add_product_view(
    IN p_product_id INT,
    IN p_user_ip TEXT, 
    IN p_interval_time TEXT -- '7 days'
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO product_views (product_id, user_ip, view_time)
    SELECT p_product_id, p_user_ip, CURRENT_TIMESTAMP AT TIME ZONE 'UTC'
    WHERE NOT EXISTS (
        SELECT 1 FROM product_views
        WHERE product_id = p_product_id 
        AND user_ip = p_user_ip 
        AND view_time > CURRENT_TIMESTAMP AT TIME ZONE 'UTC' - INTERVAL p_interval_time 
    );
END;
$$;
```

### 🔹 **Calling the Procedure**
Once the procedure is created, you can **execute** it like this:

```sql
CALL add_product_view(1, '192.168.1.1');
```

### 6. Tạo mã định danh 

Để tạo **mã định danh duy nhất** cho người dùng ngay cả khi họ **xoá cache** hoặc **clear cookie**, bạn có thể áp dụng một số phương pháp như:

### 🔹 1. **Fingerprinting Thiết Bị**
- **Lấy thông tin phần cứng & trình duyệt** (_screen size, user-agent, timezone, font hỗ trợ, v.v._).
- **Kết hợp thông tin này thành một chuỗi rồi mã hóa SHA256** để tạo ID duy nhất.

Ví dụ trong **JavaScript**:
```js
async function getDeviceFingerprint() {
    let fingerprint = [
        navigator.userAgent,
        screen.width + "x" + screen.height,
        screen.colorDepth,
        Intl.DateTimeFormat().resolvedOptions().timeZone
    ].join('|');

    const encoder = new TextEncoder();
    const hashBuffer = await crypto.subtle.digest('SHA-256', encoder.encode(fingerprint));
    return Array.from(new Uint8Array(hashBuffer)).map(b => b.toString(16).padStart(2, '0')).join('');
}

getDeviceFingerprint().then(console.log);
```
🚀 **Ưu điểm**: Không cần lưu dữ liệu vào cookie hoặc localStorage.  
⚠️ **Nhược điểm**: Nếu người dùng đổi trình duyệt, nó sẽ tạo một ID mới.

---

### 🔹 2. **Sử dụng Server-Side Device ID**
Bạn có thể lấy **IP Address + User-Agent + Device thông tin** từ yêu cầu HTTP rồi lưu trên **server**.

Ví dụ khi xử lý request trong **Node.js**:
```js
const crypto = require('crypto');

function generateDeviceID(ip, userAgent) {
    let rawString = `${ip}|${userAgent}`;
    return crypto.createHash('sha256').update(rawString).digest('hex');
}
```
🚀 **Ưu điểm**: Không bị ảnh hưởng bởi cache hoặc cookie xóa.  
⚠️ **Nhược điểm**: Người dùng có thể đổi mạng (IP khác) => tạo ID mới.

---

### 🔹 3. **Sử dụng Local Storage hoặc IndexedDB**
Đây là cách lưu mã định danh ngay trên trình duyệt mà không bị xoá khi người dùng **clear cookie**.

```js
function getOrCreateDeviceID() {
    let deviceID = localStorage.getItem("deviceID");
    if (!deviceID) {
        deviceID = crypto.randomUUID(); // Tạo UUID ngẫu nhiên
        localStorage.setItem("deviceID", deviceID);
    }
    return deviceID;
}

console.log(getOrCreateDeviceID());
```
🚀 **Ưu điểm**: Duy trì giữa các phiên duyệt.  
⚠️ **Nhược điểm**: Nếu người dùng **xoá dữ liệu duyệt web**, ID sẽ mất.

---

### 7. Tạo bảng lưu trữ tổng số lượt xem 

Bạn muốn tạo một bảng để lưu trữ tổng số lượt xem hợp lệ của từng sản phẩm? Dưới đây là cách bạn có thể thiết lập:

### 🔹 **Tạo bảng tổng lượt xem**
```sql
CREATE TABLE total_product_views (
    product_id INT PRIMARY KEY,
    total_views INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT NOW()
);
```

### 🔹 **Cập nhật tổng lượt xem**
Bạn có thể sử dụng `UPSERT` (`INSERT ... ON CONFLICT UPDATE`) để cập nhật dữ liệu khi có lượt xem mới.

```sql
INSERT INTO total_product_views (product_id, total_views, last_updated)
VALUES (1, 1, NOW())
ON CONFLICT (product_id) 
DO UPDATE SET 
    total_views = total_product_views.total_views + 1,
    last_updated = NOW();
```

💡 **Ý tưởng mở rộng:**
- Bạn có thể **tạo `pgAgent` job** để tự động cập nhật tổng lượt xem định kỳ.
- Nếu muốn tổng hợp theo tuần/tháng, bạn có thể thêm **cột `view_date`** để lưu thời điểm từng lượt xem.

Bạn có muốn thêm điều kiện nào vào hệ thống này không? 😊

8. Tạo agent job 

Bạn muốn tạo một bảng để lưu tổng số lượt xem và thiết lập một **pgAgent job** để cập nhật tự động? Dưới đây là cách bạn có thể làm điều đó.

---

### 🔹 **1. Tạo bảng lưu tổng lượt xem**
Bạn cần một bảng lưu tổng lượt xem cho từng sản phẩm, cập nhật định kỳ.

```sql
CREATE TABLE total_product_views (
    product_id INT PRIMARY KEY,
    total_views INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT NOW()
);
```

---

### 🔹 **2. Tạo Stored Procedure để cập nhật tổng lượt xem**
Bạn cần một **stored procedure** để tính lại số lượt xem hợp lệ và cập nhật vào bảng `total_product_views`.

```sql
CREATE PROCEDURE update_total_views()
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO total_product_views (product_id, total_views, last_updated)
    SELECT product_id, COUNT(*) AS total_views, NOW()
    FROM product_views
    GROUP BY product_id
    ON CONFLICT (product_id) 
    DO UPDATE SET 
        total_views = EXCLUDED.total_views,
        last_updated = EXCLUDED.last_updated;
END;
$$;
```

---

### 🔹 **3. Tạo pgAgent Job để chạy định kỳ**
Trong **pgAdmin**, bạn có thể tạo một **pgAgent job** để tự động cập nhật mỗi ngày.

#### 🔹 **Tạo job**
```sql
INSERT INTO pgagent.pga_job (jobname, jobenabled)
VALUES ('Update Total Views', true);
```

#### 🔹 **Tạo job step để gọi procedure**
```sql
INSERT INTO pgagent.pga_jobstep (jstjobid, jstname, jstkind, jstcode)
VALUES (
    (SELECT jobid FROM pgagent.pga_job WHERE jobname = 'Update Total Views'),
    'Run Update Procedure',
    'SQL',
    'CALL update_total_views();'
);
```

#### 🔹 **Lên lịch chạy job**
```sql
INSERT INTO pgagent.pga_schedule (jscjobid, jscname, jscenabled, jscminutes, jschours)
VALUES (
    (SELECT jobid FROM pgagent.pga_job WHERE jobname = 'Update Total Views'),
    'Daily Update',
    true,
    '0',
    '2' -- Chạy lúc 2h sáng mỗi ngày
);
```

---

🎯 **Tóm tắt**:
✔️ Tạo bảng `total_product_views` để lưu tổng lượt xem.  
✔️ Viết Stored Procedure `update_total_views()` để tính toán lại dữ liệu.  
✔️ Tạo **pgAgent job** để chạy `CALL update_total_views();` mỗi ngày.  

Bạn có muốn tinh chỉnh lịch chạy hoặc thêm điều kiện nào khác không? 😊

Bạn muốn tinh chỉnh lịch chạy **pgAgent job** để **cập nhật tổng số lượt xem** mỗi 7 ngày một lần? Dưới đây là cách bạn có thể làm điều đó:

### 🔹 **Cập nhật lịch chạy job trong `pgAgent`**
Bạn cần cập nhật `pgagent.pga_schedule` để lên lịch chạy công việc **mỗi tuần một lần**.

```sql
INSERT INTO pgagent.pga_schedule (jscjobid, jscname, jscenabled, jscminutes, jschours, jscweekdays)
VALUES (
    (SELECT jobid FROM pgagent.pga_job WHERE jobname = 'Update Total Views'),
    'Weekly Update',
    true,
    '0',  -- Chạy vào phút thứ 0
    '2',  -- Chạy vào 2h sáng
    '1'   -- Chạy vào thứ Hai (1 = Monday, nếu muốn chủ nhật thì dùng 0)
);
```

### 🔹 **Giải thích tham số**
- `jscminutes = '0'`: Chạy vào phút thứ **0**.
- `jschours = '2'`: Chạy vào **2h sáng**.
- `jscweekdays = '1'`: Chạy vào **thứ Hai** (Giá trị từ `0-6`, tương ứng Chủ nhật đến Thứ Bảy).

🚀 **Bạn có thể đổi `jscweekdays` nếu muốn chạy vào ngày khác trong tuần!**  
Bạn muốn chạy vào một ngày cụ thể khác không? 😊

Bạn muốn thay đổi lịch chạy của một **pgAgent job** đã tồn tại? Bạn có thể thực hiện cập nhật bằng cách tìm ID của job và sửa thông tin lịch trình.

### 🔹 **1. Xác định `jobid` của job cần cập nhật**
```sql
SELECT jobid, jobname FROM pgagent.pga_job;
```
📌 **Ghi lại `jobid` của job bạn muốn cập nhật.**

---

### 🔹 **2. Xóa lịch trình cũ nếu cần**
Bạn có thể xóa lịch trình hiện tại trước khi thêm cái mới:

```sql
DELETE FROM pgagent.pga_schedule WHERE jscjobid = [JOB_ID];
```

📌 **Thay `[JOB_ID]` bằng giá trị `jobid` đã tìm được.**

---

### 🔹 **3. Thêm lịch trình mới**
Nếu bạn muốn chạy job **mỗi tuần một lần** vào **Thứ Hai lúc 2h sáng**, sử dụng:

```sql
INSERT INTO pgagent.pga_schedule (jscjobid, jscname, jscenabled, jscminutes, jschours, jscweekdays)
VALUES (
    [JOB_ID], -- ID của job cần cập nhật
    'Weekly Update',
    true,
    '0',  -- Chạy vào phút thứ 0
    '2',  -- Chạy vào 2h sáng
    '1'   -- Chạy vào thứ Hai (1 = Monday)
);
```

✅ **Sau khi cập nhật**, pgAgent sẽ chạy job theo lịch trình mới!  

Bạn muốn chạy vào ngày hoặc giờ khác không? 😊
