FROM python:3.9-slim-bullseye
WORKDIR /usr/src/app

COPY ./requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
RUN apt update && apt install iputils-ping -y
COPY . .

CMD [ "python", "./app/netip-c.py" ]