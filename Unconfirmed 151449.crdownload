import pandas as pd
import matplotlib.pyplot as plt
import streamlit as st

st.set_page_config(page_title="Quản lý điểm sinh viên", layout="wide")

# 1. Dữ liệu minh họa của 10 sinh viên
df = pd.DataFrame({
    "Họ và tên": ["Nguyễn An", "Trần Văn Bình", "Lê Chí Hào", "Phạm Ngọc Dũng", "Hoàng Thị Hà", "Võ Khánh", "Đặng Ngọc Linh", "Bùi Tuấn Minh", "Đỗ Ngọc Nhi", "Phạm Anh Quân"],
    "Điểm chuyên cần": [9, 8, 10, 6, 7, 4, 8, 9, 5, 10],
    "Điểm giữa kỳ": [8, 7, 9, 5, 6, 4, 8, 6, 5, 9],
    "Điểm cuối kỳ": [9, 8, 9, 5, 7, 3, 7, 8, 4, 10],
})

# 2. Tính điểm và xếp loại
df["Điểm tổng kết"] = (df["Điểm chuyên cần"] * 0.2 + df["Điểm giữa kỳ"] * 0.3 + df["Điểm cuối kỳ"] * 0.5).round(2)
def xep_loai(diem):
    if diem >= 8.5: return "Giỏi"
    if diem >= 7: return "Khá"
    if diem >= 5: return "Trung bình"
    return "Yếu"
df["Xếp loại"] = df["Điểm tổng kết"].apply(xep_loai)
df.index = range(1, 11)

# 3. Bảng điểm
st.title("QUẢN LÝ ĐIỂM SINH VIÊN")
st.subheader("Bảng điểm 10 sinh viên")
st.dataframe(df, use_container_width=True)

# 4. Thống kê
st.subheader("Thống kê lớp")
trung_binh = df["Điểm tổng kết"].mean()
cao = df.loc[df["Điểm tổng kết"].idxmax()]
thap = df.loc[df["Điểm tổng kết"].idxmin()]
so_dat = (df["Điểm tổng kết"] >= 5).sum()
st.write(f"Điểm trung bình lớp: **{trung_binh:.2f}**")
st.write(f"Cao nhất: **{cao['Họ và tên']} ({cao['Điểm tổng kết']:.2f})**")
st.write(f"Thấp nhất: **{thap['Họ và tên']} ({thap['Điểm tổng kết']:.2f})**")
st.write(f"Số sinh viên đạt: **{so_dat}/10**")

# 5. Chọn sinh viên
st.subheader("Tra cứu điểm sinh viên")
ten = st.selectbox("Chọn một sinh viên", df["Họ và tên"].tolist())
sv = df[df["Họ và tên"] == ten].iloc[0]
for cot in ["Điểm chuyên cần", "Điểm giữa kỳ", "Điểm cuối kỳ", "Điểm tổng kết", "Xếp loại"]:
    st.write(f"**{cot}:** {sv[cot]}")

# 6. Biểu đồ cột ngang
st.subheader("Biểu đồ điểm tổng kết")
fig, ax = plt.subplots(figsize=(8, 5))
ax.barh(df["Họ và tên"], df["Điểm tổng kết"], color="#5B9CF6")
ax.invert_yaxis()
ax.set_xlim(0, 10)
ax.set_xticks([0, 2, 4, 6, 8, 10])
ax.set_title("Điểm tổng kết của 10 sinh viên")
ax.set_xlabel("Điểm tổng kết")
ax.set_ylabel("Họ và tên")
fig.tight_layout()
st.pyplot(fig)
plt.close(fig)

# 7. Thông tin tác giả - sửa lại trước khi nộp
st.caption("Họ và tên: [Võ Thị Ngọc Diệu] | MSSV: [051308010581]")
