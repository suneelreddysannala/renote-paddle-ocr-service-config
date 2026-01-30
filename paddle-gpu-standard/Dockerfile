FROM ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/paddleocr:2.7.0-gpu

ENV PYTHONUNBUFFERED=1 \
    OMP_NUM_THREADS=4 \
    CPU_NUM=4

WORKDIR /app

# Only install what is NOT already present
RUN pip install --no-cache-dir \
    fastapi \
    uvicorn[standard] \
    pdf2image

COPY app /app

# Warm up model (important)
RUN python - <<EOF
from paddleocr import PaddleOCR
PaddleOCR(use_gpu=True)
EOF

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "1"]
