## 11/7/21
* Get Spark installed and working on my computer
* How to run:
  1. Set up spark workers
      * `spark-class org.apache.spark.deploy.master.Master` starts the master
        * http://192.168.1.41:8080/ shows status
      * `spark-class org.apache.spark.deploy.worker.Worker 192.168.1.41:7077 --cores 2 --memory 4g` starts worker
  2. `ncat -lk 20777`
  3. Activate repo venv and run `main.py`
