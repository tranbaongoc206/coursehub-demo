1. Yêu cầu nghiệp vụ
- Mở rộng endpoint 'GET /sections' của CourseHub chấp nhận 2 query parameter tùy chọn:
  1. 'available_only' (boolean): Khi là 'true', chỉ trả về các lớp còn chỗ ('remaining > 0').
  2. 'course_code' (string): Lọc theo mã học phần, so khớp không phân biệt hoa thường và tự động loại bỏ khoảng trắng thừa.
- Backward Compatibility: Khi không truyền tham số, API duy trì đúng danh sách, cấu trúc trường và thứ tự như trước khi sửa.

2. API Contract
- Endpoint: 'GET /sections'
- Query Parameters:
  - 'available_only' (bool, optional, default = 'false'): Lọc lớp học còn chỗ.
  - 'course_code' (str, optional, default = 'None'): Lọc theo mã môn học (vd: 'INT2204', 'int2204').
- Response Status: 'HTTP 200 OK'
- Response Format: Danh sách JSON Object. Trả về mảng rỗng '[]' khi không có kết quả phù hợp.

3. Ví dụ dữ liệu
Input giả định từ Database:
- 'WEB-01' (course_code: INT2204, remaining: 0)
- 'WEB-02' (course_code: INT2204, remaining: 2)
- 'DM-01'  (course_code: INT2205, remaining: 1)

Expected Outputs:
1. 'GET /sections' (Default): '["WEB-01", "WEB-02", "DM-01"]'
2. 'GET /sections?available_only=true': '["WEB-02", "DM-01"]'
3. 'GET /sections?course_code=int2204': '["WEB-01", "WEB-02"]'
4. 'GET /sections?course_code=INT2204&available_only=true': '["WEB-02"]'
5. 'GET /sections?course_code=INT9999': '[]'