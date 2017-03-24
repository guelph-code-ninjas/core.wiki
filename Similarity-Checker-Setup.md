All commands are to be run in Vagrant from the `vagrant` user's **home directory** (`cd ~`).

`$` before a command indicates that it should be run in a regular shell; `mysql>` indicates the command should be in MySQL.

## Install the Java Runtime Environment

```
$ sudo apt-get update && sudo apt-get install default-jre
```

## Download Similarity Checker and Wrapper

```
$ wget -O jplag.jar https://github.com/jplag/jplag/releases/download/v2.11.8-SNAPSHOT/jplag-2.11.8-SNAPSHOT-jar-with-dependencies.jar
$ wget -O similarity-api.jar https://github.com/ipavl/similarity-api/releases/download/20170323/similarity-assembly-0.0.1-SNAPSHOT.jar
```

## Create the Database

Create a MySQL database called `similarity`:

```
$ mysql
mysql> create database similarity;
```

## Get Sample Assignment Data

```
$ git clone https://github.com/guelph-code-ninjas/sample-assignments submissions
```

## Run the Service

```
$ SIMILARITY_DB_USER=homestead SIMILARITY_DB_PASSWORD=secret java -jar similarity-api.jar &>/dev/null &
```

This will run the service in the background with no output using the provided database credentials as environment variables. To run it in the foreground with output, exclude the `&>/dev/null &` part of the command.

To stop the service with the service running in the background, type `fg` to bring the process to the foreground and then `CTRL+C`, or run `ps aux | grep similarity-api` and `kill <PID>` where `PID` is the id of the `java` process running the service.

## Command-line Usage

### Simulating a Submission Check

Create `postdata.json` for testing via the command line:

```
$ cat > postdata.json << EOF
{
    "assignmentId": 33,
    "threshold": 50,
    "directory": "submissions/CS110_W17/A1",
    "language": "c"
}
EOF
```

The above will check all current submissions for CS110_W17 A1 and record the pairs that are at least 50% similar.

Run the similarity check:

```
$ curl -X POST -d @postdata.json http://localhost:4910/check --header "Content-Type:application/json"
```

### Results Retrieval

Use the `assignmentId` specified above and the student's `studentId` (the student's submission directory name under `directory` above) for in place of `33` and `jdoe05` below, respectively:

```
$ curl http://localhost:4910/assignments/33/students/jdoe05
[
    {
        "assignmentId":33,
        "jPlagResult":55.76923,
        "studentB":"jsmith12",
        "studentA":"jdoe05",
        "id":1
    }
]
```

Notes:

* This will be a JSON array of results.
* It will return all results where the `assignmentId` matches and the student matches `studentA` or `studentB`.
* The results will not necessarily be available instantly, especially if there are plenty of submissions.
* The above example has been formatted - in the command line, the response will be one line.

## Checking the database

```
$ mysql
mysql> use similarity;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> select * from submissions;
+-----------+-----------+---------------+--------------+----+
| student_a | student_b | assignment_id | jplag_result | id |
+-----------+-----------+---------------+--------------+----+
| jdoe05    | jsmith12  |            33 |     55.76923 |  1 |
+-----------+-----------+---------------+--------------+----+
1 row in set (0.00 sec)
```