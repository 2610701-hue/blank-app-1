# 🎈 Blank app template

import streamlit as st

# 1. 앱 제목 설정
st.title("🔢 깔끔한 구구단 계산기")
st.markdown("2단부터 9단까지, 원하는 범위를 선택해서 확인해보세요!")

# 2. 사이드바 구성 (사용자 입력)
st.sidebar.header("설정")
start_dan = st.sidebar.slider("시작 단수", 2, 9, 2)
end_dan = st.sidebar.slider("종료 단수", 2, 9, 9)
max_num = st.sidebar.number_input("어디까지 곱할까요?", min_value=1, max_value=19, value=9)

# 3. 메인 화면 출력 로직
if start_dan > end_dan:
    st.error("시작 단수가 종료 단수보다 클 수 없습니다!")
else:
    # 탭 기능을 이용해 단수별로 깔끔하게 분리
    tabs = st.tabs([f"{i}단" for i in range(start_dan, end_dan + 1)])

    for idx, i in enumerate(range(start_dan, end_dan + 1)):
        with tabs[idx]:
            st.subheader(f"--- {i}단 ---")
            # 가독성을 위해 리스트나 텍스트로 출력
            for j in range(1, max_num + 1):
                st.write(f"**{i}** × **{j}** = `{i * j}`")

# 4. 하단 안내 (배포 팁)
st.divider()
st.info("💡 왼쪽 사이드바에서 범위를 조절하면 실시간으로 반영됩니다.")