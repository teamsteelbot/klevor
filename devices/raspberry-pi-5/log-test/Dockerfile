# TODO: pin by @sha256 digest when registry access is available.
FROM python:3.15.3-slim
WORKDIR /app
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M app
COPY --chown=app:app log_test.py .
USER app
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=5s \
    CMD ["python", "-c", "import pathlib; assert 'log_test.py' in pathlib.Path('/proc/1/cmdline').read_text()"]
CMD ["python", "log_test.py"]