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

## 11/8/21
* Talk to Dr. A, he pointed out that the UDP data would have to be unpacked. I found some stuff online about doing it in Python, look into that
* As for Spark running slowly, he said we could figure out a way to allow the class server to accept data. Or just have the data in a text file then have that as an input
* Try setting up the standalone master+workers then connecting to spark-shell using --master, can see workers on the executors page!
* spark-submit can send jobs now, I realize I was using double backslash instead of double forward slash in the spark url
* Still slow with 3 workers each with 2 cores and 1024 MB
  * Try 4 with 2x2? Still slow.
* Going to look into the args being passed into spark-submit. And look into worker number and config, as I'm seeing no CPU usage but some memory usage in task manager.

## 11/13/21
* Spark performance is a rabbithole I'm sure, so we can either broadcast udp from our PC to our own Spark cluster or use the class one
  * I'm in favor of the class one, talk to Dr. A on Monday
* For now the main todo is to test sending UDP data to a free EC2 instance or something like that
  * See https://github.com/ninedraft/python-udp/blob/master/server.py
  * Works, pretty straightforward. Allow connections for a specified port from my IP
* Got some simple packet reading functionality done, specifically the header. Thank you to Lily for telling me how this stuff works
  * As a reminder, the first X bytes of a packet are the header. Parse that using unpack_from to see what kind of packet it is
  * TODO: Ask Dr. A to set up remote connection accepting for the class server (give him our IP and desired port)
  * TODO: Determine what data we want to show on our final dashboard. We don't want to forward everything to the class header!
  * TODO: Get forwarding of relevant information working (simple UDP send to IP)
  * TODO: Figure out what Python dashboarding/live data program we're using (DF's don't seem to be it)
* TODO: Make the TODO's into issues

## 11/26/21
* Get TCP communication working via an ssh tunnel
* Going to set up forwarding from F1 to the class server
* But first, what data to show?
  * Must-haves
    * Track and air temps (session packet)
    * Brake and tire temps (telemetry packet)
    * Lap times graph (lap data packet)
  * Would be nice
    * G force circle?

## 11/30/21
* I think instead of having a big dashboard thing, we just do lap distance vs lap time and indicate where we're fast/slow
  * Have our fastest lap plotted on a graph (x = distance, y = time) and have some vertical line indicating where we are
  * Have our current lap plotted on the same graph in a different color

## 12/1/21
* I think we can accumulate time and location data over SLEEP_TIME, bundle it into a string, then send it over TCP to the server
  * Then we use streaming to average the time and location data pairs and stick it in a df?
* Ugh. Can't mutate shit in map, I'm thinking:
1) Collect g force data over SLEEP_TIME and bundle
2) Send to server
3) Server averages g force data -> returns some string circle to represent g force data

Proof of concept:
![](https://i.imgur.com/WuKHatP.jpeg)
* Problems sending tcp data directly to spark
  * Brain blast, do another socket read, then just use netcat with python print with flush to get it workin