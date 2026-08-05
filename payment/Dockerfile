From python: 3.9
WORKDIR : /app
COPY requirements.txt .
COPY *.py .
RUN pip3 install -r requirements.txt
ExecStart=/usr/local/bin/uwsgi --ini payment.ini
CMD ["uwsgi", "--ini", "payment.ini"]