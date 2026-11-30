# BÀI TẬP: SORT AN ARRAY -- LEETCODE 912

## 1. Xác định Input/Output

Đề bài yêu cầu sắp xếp một mảng số nguyên theo thứ tự tăng dần.

-   **Input:** Một mảng số nguyên `nums`. Mảng có thể chứa số âm, số
    dương, số 0 và các phần tử trùng nhau.
-   **Output:** Mảng `nums` sau khi được sắp xếp theo thứ tự từ nhỏ đến
    lớn. Các phần tử vẫn được giữ nguyên, chỉ thay đổi vị trí.

**Ví dụ:**

Input:

``` text
nums = [5, 2, 3, 1]
```

Output:

``` text
[1, 2, 3, 5]
```

## 2. Xác định giải thuật

Sau khi tìm hiểu đề bài, em lựa chọn thuật toán **Insertion Sort (sắp
xếp chèn)** để giải quyết bài toán. Em lựa chọn thuật toán này vì cách
hoạt động tương đối đơn giản và phù hợp với những kiến thức đã được học
trên lớp.

Có thể hình dung cách hoạt động của Insertion Sort giống như khi chúng
ta sắp xếp các quân bài trên tay. Ban đầu, em coi phần tử đầu tiên của
mảng đã được sắp xếp. Sau đó, em lần lượt lấy từng phần tử tiếp theo để
đưa vào đúng vị trí trong phần mảng đã sắp xếp.

Khi lấy một phần tử, em so sánh nó với các phần tử đứng trước. Nếu phần
tử đứng trước lớn hơn phần tử đang xét thì dịch chuyển phần tử đó sang
bên phải. Sau khi tìm được vị trí phù hợp, em đưa phần tử đang xét vào
vị trí vừa tìm.

Em tiếp tục thực hiện các bước trên cho đến khi duyệt hết mảng. Khi đó,
các phần tử trong mảng sẽ được sắp xếp theo thứ tự tăng dần.

Độ phức tạp của thuật toán: - Trường hợp tốt nhất: `O(n)` khi mảng đã
được sắp xếp. - Trường hợp trung bình: `O(n²)`. - Trường hợp xấu nhất:
`O(n²)` khi mảng được sắp xếp theo thứ tự giảm dần. - Bộ nhớ phụ: `O(1)`
vì thuật toán sắp xếp trực tiếp trên mảng ban đầu.

## 3. Viết mã giả

``` text
Bắt đầu

Nhập mảng nums
n = số phần tử của mảng

Cho i chạy từ 1 đến n - 1:
    key = nums[i]
    j = i - 1

    Trong khi j >= 0 và nums[j] > key:
        nums[j + 1] = nums[j]
        j = j - 1

    nums[j + 1] = key

Trả về mảng nums

Kết thúc
```

## 4. Demo với một mảng có ít nhất 5 phần tử

Em sử dụng mảng ban đầu:

``` text
[5, 3, 4, 1, 2]
```

**Lần 1:** Em lấy phần tử `3` để chèn vào phần mảng đứng trước nó là
`[5]`. Vì `5` lớn hơn `3`, em dịch chuyển `5` sang phải rồi đưa `3` vào
vị trí đầu tiên.

``` text
[3, 5, 4, 1, 2]
```

**Lần 2:** Em lấy phần tử `4` để chèn vào phần mảng `[3, 5]`. Vì `5` lớn
hơn `4`, em dịch chuyển `5` sang phải. Phần tử `3` nhỏ hơn `4` nên em
đặt `4` ngay sau `3`.

``` text
[3, 4, 5, 1, 2]
```

**Lần 3:** Em lấy phần tử `1` để chèn vào phần mảng `[3, 4, 5]`. Các
phần tử `3`, `4`, `5` đều lớn hơn `1`, vì vậy em dịch chuyển chúng sang
phải và đưa `1` vào đầu mảng.

``` text
[1, 3, 4, 5, 2]
```

**Lần 4:** Em lấy phần tử `2` để chèn vào phần mảng `[1, 3, 4, 5]`. Em
dịch chuyển các phần tử `3`, `4`, `5` sang phải. Vì `1` nhỏ hơn `2`, em
đặt `2` ngay sau `1`.

``` text
[1, 2, 3, 4, 5]
```

Sau khi thực hiện hết các lần chèn, mảng thu được là:

``` text
[1, 2, 3, 4, 5]
```

Như vậy, mảng ban đầu đã được sắp xếp theo thứ tự tăng dần.

## 5. Mã nguồn chương trình C

Để kiểm tra cách hoạt động của thuật toán, em viết chương trình C# dưới
đây. Chương trình sử dụng một mảng gồm 5 phần tử, gọi hàm `SortArray` để
sắp xếp rồi in kết quả ra màn hình.

``` csharp
using System;

class Program
{
    static int[] SortArray(int[] nums)
    {
        int n = nums.Length;

        for (int i = 1; i < n; i++)
        {
            int key = nums[i];
            int j = i - 1;

            while (j >= 0 && nums[j] > key)
            {
                nums[j + 1] = nums[j];
                j--;
            }

            nums[j + 1] = key;
        }

        return nums;
    }

    static void Main()
    {
        int[] nums = { 5, 3, 4, 1, 2 };

        Console.WriteLine("Mang ban dau:");

        foreach (int x in nums)
        {
            Console.Write(x + " ");
        }

        int[] result = SortArray(nums);

        Console.WriteLine("\nMang sau khi sap xep:");

        foreach (int x in result)
        {
            Console.Write(x + " ");
        }

        Console.ReadKey();
    }
}
```

**Kết quả khi chạy chương trình:**

``` text
Mang ban dau:
5 3 4 1 2

Mang sau khi sap xep:
1 2 3 4 5
```

## Kết luận

Qua bài tập này, em đã áp dụng thuật toán Insertion Sort để sắp xếp một
mảng số nguyên theo thứ tự tăng dần. Trong quá trình thực hiện, em hiểu
rõ hơn cách lấy một phần tử, dịch chuyển các phần tử lớn hơn sang bên
phải và chèn phần tử đó vào vị trí phù hợp.

Theo em, Insertion Sort dễ hiểu và phù hợp với mảng có số lượng phần tử
nhỏ. Tuy nhiên, khi mảng có nhiều phần tử, thuật toán có thể mất nhiều
thời gian do độ phức tạp trung bình và xấu nhất là `O(n²)`.

**Lưu ý:** Bài LeetCode 912 có giới hạn dữ liệu lớn và yêu cầu thuật
toán hiệu quả hơn. Insertion Sort được sử dụng ở đây để minh họa thuật
toán đang học; chương trình có thể không vượt qua toàn bộ bộ kiểm thử
của LeetCode do giới hạn thời gian.
