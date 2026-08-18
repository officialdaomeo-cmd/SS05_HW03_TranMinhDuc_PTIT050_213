Giải trình giải pháp validate dữ liệu

Em sẽ xử lý dữ liệu theo thứ tự:

Kiểm tra request có null hay không.
Kiểm tra checkInDate, checkOutDate, roomType có bị thiếu hoặc rỗng.
Dùng Regex ^\d{4}-\d{2}-\d{2}$ để kiểm tra ngày có đúng định dạng yyyy-MM-dd.
Sau khi qua Regex mới sử dụng LocalDate.parse().
Kiểm tra ngày nhận phòng phải trước ngày trả phòng.
Kiểm tra loại phòng có được hệ thống hỗ trợ hay không.
Nếu có lỗi ở bất kỳ bước nào thì không throw Exception, mà trả về RoomCheckResponse với isSuccess = false và message giải thích rõ lỗi.
Nếu hợp lệ thì thực hiện logic kiểm tra phòng và trả về kết quả thành công.

Cách này giúp Tool trở nên an toàn hơn khi làm việc với LLM. Khi nhận được isSuccess = false, AI có thể đọc message và yêu cầu khách hàng bổ sung hoặc sửa lại thông tin thay vì làm đứt luồng hội thoại.

Mã nguồn Java sau khi refactor
import org.springframework.ai.tool.annotation.Tool;


        // 4. Parse ngày an toàn
        LocalDate start;
        LocalDate end;


        try {
            start = LocalDate.parse(request.checkInDate());
            end = LocalDate.parse(request.checkOutDate());
        } catch (DateTimeParseException e) {


            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày không hợp lệ. "
                            + "Vui lòng kiểm tra ngày, tháng và năm rồi nhập lại theo yyyy-MM-dd."
            );
        }


        // 5. Kiểm tra logic nghiệp vụ
        if (!start.isBefore(end)) {


            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Ngày nhận phòng phải trước ngày trả phòng. "
                            + "Vui lòng kiểm tra và nhập lại khoảng thời gian lưu trú."
            );
        }


        // 6. Kiểm tra loại phòng
        String roomType = request.roomType().trim();


        boolean supported = SUPPORTED_ROOM_TYPES.stream()
                .anyMatch(type -> type.equalsIgnoreCase(roomType));


        if (!supported) {


            return new RoomCheckResponse(
                    false,
                    false,
                    0,
                    "Loại phòng '" + roomType
                            + "' chưa được hỗ trợ. "
                            + "Vui lòng chọn Deluxe hoặc Standard."
            );
        }


        // 7. Logic kiểm tra phòng
        boolean isAvailable = roomType.equalsIgnoreCase("Deluxe");


        double pricePerNight = roomType.equalsIgnoreCase("Deluxe")
                ? 1_500_000
                : 1_000_000;


        // 8. Trả kết quả thành công
        if (isAvailable) {
            return new RoomCheckResponse(
                    true,
                    true,
                    pricePerNight,
                    "Phòng " + roomType
                            + " còn trống từ "
                            + start
                            + " đến "
                            + end
                            + "."
            );
        }


        return new RoomCheckResponse(
                true,
                false,
                pricePerNight,
                "Phòng " + roomType
                        + " hiện đã hết phòng trong khoảng thời gian yêu cầu."
        );
    }
}
Kết luận
