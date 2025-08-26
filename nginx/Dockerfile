# alfg/nginx-rtmp 이미지 사용 (ffmpeg 내장)
FROM alfg/nginx-rtmp

# --- 1. 호스트의 설정 파일 및 스크립트 복사 ---
COPY ./nginx.conf /etc/nginx/nginx.conf.template

# --- 2. 컨테이너 내부 환경 설정 ---

# ✅ 스크립트 '2개'에 모두 실행 권한(+x)을 부여합니다.
RUN mkdir -p /opt/data/hls /opt/data/thumbnails && \
    chmod -R 777 /opt/data

# 포트 노출
EXPOSE 80
EXPOSE 1935