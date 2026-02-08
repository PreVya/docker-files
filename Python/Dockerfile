#can use alpine also but slim is better in case of python
FROM python:3.11-slim 

WORKDIR /app

# Prevents Python from writing pyc files. (after execution of say pyhton main.py or etc the main CMD command, .pyc files are generated. Python first compiles your code to bytecode, then runs it. So next time, it loads the .pyc file directly → slightly faster startup.)So these files unnecessarily increase the image. Thus disable the files.
ENV PYTHONDONTWRITEBYTECODE=1

#By default, Python buffers output. Ex: print() stmts in logs. These are not showed immediately. "docker logs container_name" states the logs. If bufferring is on then logs take lot of time to show and hence turn it off.
ENV PYTHONUNBUFFERED=1

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

#You cannot give root user access if linux machine inside the docker container .. instead make a user named appuser and -m option creates its home dir. This is container's linux not host.
RUN useradd -m appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn","app.main:app","--host","0.0.0.0","--port","8000"]

