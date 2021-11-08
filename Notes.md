## 11/7/21
* Get Spark installed and working on my computer
* How to run:
  1. Set up spark workers
      * `spark-class org.apache.spark.deploy.master.Master` starts the master
        * http://192.168.1.41:8080/ shows status
      * `spark-class org.apache.spark.deploy.worker.Worker 192.168.1.41:7077 --cores 2 --memory 4g` starts worker
  2. `ncat -lk 20777`
  3. Activate repo venv and run `main.py`
* Runs slow, about 10 seconds of run time for every second of display. Compared to the notebook which seems instantaneous
* Going to ask Dr. A about this during lab, not sure how to actually utilize these workers. Using spark-submit to send a job to them doesn't show any active jobs on the monitoring page, but rather the one that comes when running spark-shell. Try to use [this page](https://spark.apache.org/docs/latest/submitting-applications.html) to get it to run faster, but to no avail. Tried increasing the amount of memory given, tried using local[4] local[8] and local[*]

