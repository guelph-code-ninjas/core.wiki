All commands are to be run in Vagrant from the `vagrant` user's **home directory** (`cd ~`).

## Install the Java Runtime Environment

```
$ sudo apt-get update && sudo apt-get install default-jre
```

## Download Similarity Checker and Wrapper

```
wget -O jplag.jar https://github.com/jplag/jplag/releases/download/v2.11.8-SNAPSHOT/jplag-2.11.8-SNAPSHOT-jar-with-dependencies.jar
# TODO: wrapper download
```

## Create the Database

Create a MySQL database called `similarity`:

```
$ mysql
mysql> create database similarity;
```

## Get Sample Assignment Data

// TODO

## Run the Service

```
$ java -jar similarity-api.jar &>/dev/null &
```

This will run the service in the background with no output. To run it in the foreground with output, exclude `&>/dev/null &`.

## Command-line Usage

Create `postdata.json` for testing via the command line:

```
$ cat > postdata.json << EOF
{
    "assignmentId": 33,
    "threshold": 80,
    "directory": "submissions/CIS1500_W17/A1",
    "language": "c"
}
EOF
```

Run the similarity check:

```
$ curl -X POST -d @postdata.json http://localhost:4910/check --header "Content-Type:application/json"
```

Retrieve data for a student for the given assignment:

```
$ curl http://localhost:4910/assignments/33/students/student1
[
    {
        "assignmentId":33,
        "jPlagResult":91.89189,
        "studentB":"student3",
        "studentA":"student1",
        "id":1
    }
]
```

Notes:

* This will be a JSON array of results.
* The above example has been formatted - in the command line, it will be one line.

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
| student1  | student3  |            33 |     91.89189 |  1 |
+-----------+-----------+---------------+--------------+----+
1 row in set (0.00 sec)
```