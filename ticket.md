# Tài liệu thiết kế định danh tác vụ

Đây là tài liệu tham chiếu từ repository μEDP, được sử dụng để hướng dẫn việc định danh các tác vụ trong dự án. Tài liệu này cung cấp các nguyên tắc và hướng dẫn để thiết kế các ID cho các tác vụ, giúp đảm bảo rằng các tác vụ được quản lý và thực thi đúng cách trong hệ thống.

## Giới thiệu

Tài liệu này trình bày các khái niệm và định nghĩa liên quan đến việc định danh các tác vụ (task) trong dự án μEDP. Việc định danh tác vụ giúp định danh và phân phối tác vụ một cách hiệu quả, đảm bảo rằng các tác vụ được quản lý và thực thi đúng cách trong hệ thống.

## Nguyên tắc định danh tác vụ

1. Tránh đặt tên ID theo phiên bản vì thay đổi theo thời gian. Thay vào đó, hãy sử dụng các tên ID mang tính chất ổn định và không thay đổi theo phiên bản.
2. Tránh đặt tên ID theo số thứ tự tuyến tính, vì điều này có thể dẫn đến sự nhầm lẫn và khó quản lý khi số lượng tác vụ tăng lên. Thay vào đó, hãy sử dụng các tên ID mang tính chất mô tả và dễ hiểu.

## Thiết kế ID cho các tác vụ

Các ID của các tác vụ nên được thiết kế theo các nguyên tắc sau:

```design
[PREFIX] - [INDEX]
```

Tiền tố đại diện cho phạm vi ảnh hưởng của Task. Nó bất biến cho dù Task đó bị đẩy sang bất kỳ phiên bản nào.

Chỉ số (INDEX) là một số nguyên duy nhất để phân biệt các Task trong cùng một phạm vi ảnh hưởng.

## Bộ tiền tố

1. `[POLICY - XXX]` dành cho việc tác động, thay đổi, và cập nhật các chính sách, bao gồm các chính sách về quản lý dự án, quy trình làm việc, và các chính sách khác liên quan đến dự án.
2. `[TOOL - XXX]` dành cho việc quản lý tiến độ phát triển của các tool hỗ trợ policy.
3. `[REPO - XXX]` dành cho các tác vụ liên quan đến kho lưu trữ mã nguồn, bao gồm các tác vụ như quản lý nhánh, hợp nhất mã nguồn, và các tác vụ khác liên quan đến kho lưu trữ.

## Directive cho Comment Anchors

Sử dụng `@!` và `<+` để đánh dấu các comment anchors trong mã nguồn. Các comment anchors này giúp định danh và phân phối các tác vụ một cách hiệu quả, đảm bảo rằng các tác vụ được quản lý và thực thi đúng cách trong hệ thống.
