<!--
# SPDX-FileCopyrightText: Copyright (c) 2021-2023 NVIDIA CORPORATION \& AFFILIATES. All rights reserved.
# SPDX-License-Identifier: LicenseRef-NvidiaProprietary
#
# NVIDIA CORPORATION, its affiliates and licensors retain all intellectual
# property and proprietary rights in and to this material, related
# documentation and any modifications thereto. Any use, reproduction,
# disclosure or distribution of this material and related documentation
# without an express license agreement from NVIDIA CORPORATION or
# its affiliates is strictly prohibited.

# Spear Phishing Inference Workflow

The Spear Phishing Inference workflow operates on email bodies as input, executing multiple intent calculations concurrently, each with its specific model.These intents play a crucial role in deciding whether the sender's email is benign or phishing. It also acquires historical sketches from databases and combines them with incoming data. The resulting output, comprising intents, sketches, and raw email content, undergoes an enrichment process before being forwarded for inference.

At the beginning of the pipeline, the phishing inference model registered in MLflow is loaded and will be used for inference. Furthermore, the prediction results are forwarded to the sketch aggregator for updating the sketches, which are then written back to the database (facilitates the inference model in making well-informed decisions on incremental data). Simultaneously, a copy of the results is published to a Kafka topic.

!\[Spear Phishing Inference Kafka Workflow](./images/sp\_inference\_kafka.jpg)

## Build the Morpheus Release Image

From the root of the Morpheus Private repo:

```bash
./external/morpheus/docker/build\_container\_release.sh
```

## Build and Run Instructions

To get started, follow the steps below from the root of the Morpheus Private repo:

1. Build the necessary containers

```bash
   export MORPHEUS\_CONTAINER\_VERSION="$(git -C external/morpheus describe --tags --abbrev=0)-runtime"
   cd examples/spear\_phishing
   docker compose build
   ```

2. Start the Docker containers using Docker Compose:

```bash
   docker compose up -d
   ```

3. Access the Morpheus Pipeline container:

&#x20;   ```bash
    docker compose exec morpheus\_pipeline bash
    ```

4. Create input (`spear\_phishing\_input`) and output (`spear\_phishing\_output`) Kafka topics for spear phishing workflow, run the following command within the Morpheus pipeline container:

&#x20;   ```bash
    # Create the input topic
    python ./scripts/kafka\_helper.py \\
            --bootstrap\_servers kafka:19092 topic \\
            --create spear\_phishing\_input \\
            --num\_partitions 3 \\
            --replication\_factor 1

    # Create the output topic
    python ./scripts/kafka\_helper.py \\
            --bootstrap\_servers kafka:19092 topic \\
            --create spear\_phishing\_output \\
            --num\_partitions 3 \\
            --replication\_factor 1
    ```

## Creating Databases and Populating with Sketches

The tables in this database are essential for the spear phishing inference workflow. They store sender sketch information generated from the sender's previous appearances. These sketches play a crucial role in determining whether an email is benign or phishing based on the inference model's decision-making process.

To create databases and populate historic sender sketches, run the following command within the Morpheus pipeline container:

```bash
python ./scripts/db\_helper.py \\
    --db\_host db \\
    --db\_port 5432 \\
    --db\_name mydatabase \\
    --db\_dialect postgresql \\
    make-dbs-populate \\
    --dir\_path /workspace/private\_examples/data/spear\_phishing/sketches/
```

Available CLI options:

|Flag|Type|Description|
|-|-|-|
|--db\_dialect|Text|The database dialect(s) to use. Can be specified multiple times.|
|--dir\_path|Text|The directory where the JSON files are located.|
|--db\_user|Text|The username for the database connection.|
|--db\_password|Text|The password for the database connection.|
|--db\_host|Text|The host for the database connection.|
|--db\_port|INTEGER|The port for the database connection.|
|--db\_name|Text|The name of the database.|

## Publish ONNX Model with MLflow

To publish spear phishing ONNX model to MLflow, run the following command within the Morpheus pipeline container:

```bash
python ./scripts/publish\_onnx\_model\_mlflow.py \\
   --relative\_path models/phishing/phishing.onnx \\
   --tracking\_uri http://mlflow:5000 \\
   --model\_name phishing.onnx
```

Available CLI options:

|Flag|Type|Description|
|-|-|-|
|--relative\_path|Text|Relative path to the ONNX model file.|
|--tracking\_uri|Text|MLflow tracking URI.|
|--model\_name|Text|Name of the model to be registered in MLflow.|



## Spear Phishing Inference Workflow



The spear phishing inference workflow incorporates the Phishing ONNX model, which utilizes the aggregated sketch data retrieved from the database along with the results generated by the intent models. This combined information is then processed by the inference model to classify emails as either benign or phishing. By leveraging the insights from both the sketch data and intent model outputs, the model improves the accuracy of its predictions and effectively identifies potential phishing emails.

For spear phishing inference, execute the following command within the Morpheus pipeline container:

```bash
python phishing\_inference\_kafka.py \\
    --log\_level INFO \\
    --intent money \\
    --intent banking \\
    --intent crypto \\
    --model\_name phishing.onnx \\
    --bootstrap\_servers kafka:19092 \\
    --input\_topic spear\_phishing\_input \\
    --group\_id morpheus \\
    --sender\_sketch\_db\_driver\_name postgresql+psycopg2 \\
    --sender\_sketch\_db\_host db \\
    --sender\_sketch\_db\_password password \\
    --sender\_sketch\_db\_port 5432 \\
    --sender\_sketch\_db\_username user \\
    --sender\_sketch\_db\_database\_name mydatabase \\
    --output\_topic spear\_phishing\_output
```

Available CLI options:

|Flag|Type|Description|
|-|-|-|
|--bootstrap\_servers|TEXT|Comma-separated list of bootstrap servers. \[env var: PHISHING\_BOOTSTRAP\_SERVERS]|
|--detection\_threshold|FLOAT|Threshold for detection|
|--disable\_commit|TEXT|Enabling this option will skip committing messages as they are pulled off the server. This is only useful for debugging, allowing the user to process the same messages multiple times|
|--disable\_pre\_filtering||Enabling this option will skip pre-filtering of JSON messages. This is only useful when inputs are known to be valid JSON.|
|--group\_id|TEXT|Used to uniquely identify a Kafka consumer group. \[env var: PHISHING\_GROUP\_ID]|
|--input\_topic|TEXT|Kafka topic to read from \[env var: PHISHING\_INPUT\_TOPIC; required]|
|--output\_topic|TEXT|Kafka topic to write \[env var: PHISHING\_OUTPUT\_TOPIC; required]|
|--intent \[money\|banking\|crypto]||Intents to detect for email enrichment|
|--intents\_conf|TEXT|Available intents configuration file \[env var: PHISHING\_INTENTS\_CONF]|
|--sketch\_tables\_conf|TEXT|Available sketch tables configuration file \[env var: PHISHING\_SKETCH\_TABLES\_CONF]|
|--max\_batch\_size|INTEGER|Maximum batch size|
|--sketch \[meta\|syntax\|time]|TEXT|Sketches to use for email enrichment|
|--log\_level \[CRITICAL\|FATAL\|ERROR\|WARN\|WARNING\|INFO\|DEBUG]|TEXT|Specify the logging level to use.|
|--poll\_interval|TEXT|Polling interval to check for messages.|
|--sender\_sketch\_db\_database\_name|TEXT|Name of the sender sketch DB \[env var: PHISHING\_SENDER\_SKETCH\_DB\_DATABASE\_NAME]|
|--sender\_sketch\_db\_driver\_name|TEXT|Sender sketch DB driver name (postgres+psycopg2) \[env var: PHISHING\_SENDER\_SKETCH\_DB\_DRIVER\_NAME]|
|--sender\_sketch\_db\_host|TEXT|Sender sketch endpoint DB hostname \[env var: PHISHING\_SENDER\_SKETCH\_DB\_HOST]|
|--sender\_sketch\_db\_password|TEXT|Sender sketch DB password \[env var: PHISHING\_SENDER\_SKETCH\_DB\_PASSWORD]|
|--sender\_sketch\_db\_port|TEXT|Sender sketch endpoint DB port \[env var: PHISHING\_SENDER\_SKETCH\_DB\_PORT]|
|--sender\_sketch\_db\_username|TEXT|Sender sketch DB username \[env var: PHISHING\_SENDER\_SKETCH\_DB\_USERNAME]|
|--tracking\_uri|TEXT|The MLflow tracking URI to connect to the tracking backend. \[env var: PHISHING\_TRACKING\_URI]|
|--model\_name|TEXT|Name of the model to be registered in MLflow. \[env var: PHISHING\_MODEL\_NAME; required]|
|--raise\_on\_failure||Used to raise an exception on failure|
|--silence\_monitors||Controls whether monitors will be verbose.|
|--silence\_prometheus||Controls whether monitors write to Prometheus.|
|--prometheus\_host|TEXT|Prometheus host. \[env var: PHISHING\_PROMETHEUS\_HOST]|
|--prometheus\_port|INTEGER|Prometheus port. \[env var: PHISHING\_PROMETHEUS\_PORT]|
|--prometheus\_app\_name|TEXT|Prometheus application name. \[env var: PHISHING\_PROMETHEUS\_APP\_NAME]|



## Producing Input Messages to the Kafka Topic

To publish data to the `spear\_phishing\_input` topic, open a new terminal window and run the following command from the `spear\_phishing` root:

```bash
docker compose exec -it morpheus\_pipeline bash -lc "source activate morpheus \&\& \\
    python ./scripts/kafka\_helper.py \\
        --bootstrap\_servers kafka:19092 \\
        publish \\
        --topic spear\_phishing\_input \\
        --file\_path ../data/spear\_phishing/phishing/inference.csv"
```

**Note**: To continuously produce messages, include the argument --interval <value in seconds, e.g., 10> in the above command.

## View Inference Results from the Kafka Topic

To monitor the inference results from the output Kafka topic, open a new terminal window and execute the following command from the `spear\_phishing` root:

```bash
docker compose exec -it morpheus\_pipeline bash -lc "source activate morpheus \&\& \\
    python ./scripts/kafka\_helper.py \\
        --bootstrap\_servers kafka:19092 \\
        consume \\
        --topic spear\_phishing\_output"
```

Output:

```json
{"subject":" Subject: Verification of Identity","body":" Dear \[Customer],\\nWe are unable to verify your identity without your social security number. Please provide us with the following information so that we can process your request.","arrival\_time":"2023-04-06 04:43:01","sender":"CassieBerger@example.com","intents":"{'money': {'label': 'NonMoney', 'id': 1, 'score': 0.9999246597290039}, 'banking': {'label': 'Personal', 'id': 0, 'score': 0.9999246597290039}, 'crypto': {'label': 'NonCrypto', 'id': 1, 'score': 0.9999686479568481}}","label":"phish","source":"ssn","extra\_info":"spoofed","sender\_hash":"c3eaab12e52997f024c6d47054d279a67af49ef9ed29837bc5212204e4ef6d5f","intent\_money":1,"intent\_banking":0,"intent\_crypto":1,"syntax\_sim":-6.6202285472,"incoming\_token\_hashes":"{\\"1309092164\\": 1, \\"2346511807\\": 1, \\"2618189322\\": 1, \\"1248783352\\": 1, \\"790639437\\": 3, \\"1203946236\\": 1, \\"630045422\\": 1, \\"1917092405\\": 1, \\"1476541802\\": 2, \\"1724298044\\": 1, \\"1469108510\\": 1, \\"315591774\\": 1, \\"1811712922\\": 3, \\"2913944720\\": 1, \\"1312705204\\": 1, \\"4165983680\\": 1, \\"4106954544\\": 1, \\"442157200\\": 1, \\"848570348\\": 1, \\"3381516678\\": 1, \\"1761833221\\": 1, \\"1032396309\\": 1, \\"3946457496\\": 1, \\"910521924\\": 1, \\"1494935469\\": 1, \\"4182643143\\": 1, \\"2265422990\\": 1, \\"4178868472\\": 1, \\"3304214560\\": 1, \\"1184636312\\": 2, \\"979173928\\": 1, \\"3436388369\\": 1, \\"188186515\\": 1, \\"329710401\\": 1, \\"2579260859\\": 1, \\"1000127266\\": 1, \\"609780265\\": 1, \\"3137253745\\": 1, \\"3310436519\\": 1, \\"4039373910\\": 1, \\"260351436\\": 1, \\"4131568695\\": 1, \\"3536727520\\": 1, \\"4106409351\\": 1}","new\_intent":0,"time\_liklihood":0.0,"preds":"phish","probs":{"0":0.1442121565,"1":0.8557878733},"benign\_score":0.1442121565,"phish\_score":0.8557878733}
...
...
```

## Direct ingest of SMTP messages

Instead of using kafka to specify existing message sets, we can also run a more inline production style pipeline that
is capable of directly consuming SMTP messages. This is done by specifying the`-smtp-filter-port` flag to our pipeline a
spinning up an additional `Postfix` container, which will act as our mock email service for this example.

By default, we will tell the postfix service that it will be serving as the `mail.morpheus.xyz` host, and delivering
all messages to the `morpheus.xyz` domain.

!\[Spear Phishing Inference Postfix Workflow](./images/sp\_inference\_postfix.jpg)

**From your Morpheus container**

```bash
python phishing\_inference\_smtp.py \\
    --log\_level INFO \\
    --intent money \\
    --intent banking \\
    --intent crypto \\
    --model\_name phishing.onnx \\
    --sender\_sketch\_db\_driver\_name postgresql+psycopg2 \\
    --sender\_sketch\_db\_host db \\
    --sender\_sketch\_db\_password password \\
    --sender\_sketch\_db\_port 5432 \\
    --sender\_sketch\_db\_username user \\
    --sender\_sketch\_db\_database\_name mydatabase \\
    --smtp\_filter\_port 10025 \\
    --smtp\_sub\_port 10026 \\
    --smtp\_sub\_host postfix
```

**From your examples/spear\_phishing directory**

```
docker compose up postfix
```

## Producing input emails to our Postfix service

For this example, we will use the linux `swaks` utility to send a test email to our Postfix service.

```bash
apt update \&\& apt install swaks
```

Next, we generate a test email and send it to our Postfix service. Note here that we are using the `morpheus.xyz` domain
and that we are sending messages between two dummy users within the container: `morpheus\_postfix\_user\_1` and
`morpheus\_postfix\_user\_2`.

```bash
swaks --to morpheus\_postfix\_user\_1@morpheus.xyz --from morpheus\_postfix\_user\_2@morpheus.xyz --server localhost:2525
=== Trying localhost:2525...
=== Connected to localhost.
<-  220 mail.morpheus.xyz ESMTP Postfix (Ubuntu)
<-  250-mail.morpheus.xyz
<-  250-PIPELINING
<-  250-SIZE 10240000
<-  250-VRFY
<-  250-ETRN
<-  250-STARTTLS
<-  250-ENHANCEDSTATUSCODES
<-  250-8BITMIME
<-  250-DSN
<-  250 CHUNKING
 -> MAIL FROM:<morpheus\_postfix\_user\_2@morpheus.xyz>
<-  250 2.1.0 Ok
 -> RCPT TO:<morpheus\_postfix\_user\_1@morpheus.xyz>
<-  250 2.1.5 Ok
 -> DATA
<-  354 End data with <CR><LF>.<CR><LF>
 -> Date: Mon, 24 Jul 2023 15:45:44 -0600
 -> To: morpheus\_postfix\_user\_1@morpheus.xyz
 -> From: morpheus\_postfix\_user\_2@morpheus.xyz
 -> Subject: test Mon, 24 Jul 2023 15:45:44 -0600
 -> Message-Id: <20230724154544.1309241@xxx>
 -> X-Mailer: swaks v20190914.0 jetmore.org/john/code/swaks/
 ->
 -> This is a test mailing
 ->
 ->
 -> .
<-  250 2.0.0 Ok: queued as 1AFDA37A0BCC
 -> QUIT
<-  221 2.0.0 Bye
=== Connection closed with remote host.
```

From the output we can see that our test message was accepted by the Postfix service, and we just need to verify that
it was forwarded to our Morpheus pipeline and delivered to our test user.

Looking at our Postfix container logs, we should see something similar to the following:

```
...snip...
spear\_phishing-postfix-1  | Jul 24 22:02:24 3d1abe9a223e postfix/qmgr\[105]: 5ABE037A0BE3: from=<morpheus\_postfix\_user\_2@morpheus.xyz>, size=733, nrcpt=1 (queue active)
spear\_phishing-postfix-1  | Jul 24 22:02:24 3d1abe9a223e postfix/smtp\[211]: 54D6E37A0BDC: to=<morpheus\_postfix\_user\_1@morpheus.xyz>, relay=127.0.0.1\[127.0.0.1]:10025, delay=0.03, delays=0.01/0/0/0.02, dsn=2.0.0, status=sent (250 Message accepted for delivery)
spear\_phishing-postfix-1  | Jul 24 22:02:24 3d1abe9a223e postfix/local\[213]: 5ABE037A0BE3: to=<morpheus\_postfix\_user\_1@morpheus.xyz>, relay=local, delay=0.01, delays=0/0/0/0, dsn=2.0.0, status=sent (delivered to mailbox)
```

The `250 Message accepted for delivery` indicates that our message was sucessfully forwarded and accepted by the
spear Phishing service, and then subsequently `delivered to mailbox` by our Postfix service.

## View Inference Results in the form of our delivered SMTP message.

Once we've confirmed our message has been successfully processed and delivered, we can view the resulting delivered
message.

Open a new terminal window and run the following command from the `spear\_phishing` root:

```bash
docker compose exec postfix cat /var/mail/morpheus\_postfix\_user\_1
```

Output:

```
From morpheus\_postfix\_user\_2@morpheus.xyz  Mon Jul 24 22:02:24 2023
Return-Path: <morpheus\_postfix\_user\_2@morpheus.xyz>
X-Original-To: morpheus\_postfix\_user\_1@morpheus.xyz
Delivered-To: morpheus\_postfix\_user\_1@morpheus.xyz
Received: from \[172.17.48.2] (unknown \[127.0.0.1])
        by mail.morpheus.xyz (Postfix) with ESMTP id 5ABE037A0BE3
        for <morpheus\_postfix\_user\_1@morpheus.xyz>; Mon, 24 Jul 2023 22:02:24 +0000 (UTC)
Received: from xxx (unknown \[xxx.xxx.xxx.xxx])
        by mail.morpheus.xyz (Postfix) with ESMTP id 54D6E37A0BDC
        for <morpheus\_postfix\_user\_1@morpheus.xyz>;
 Mon, 24 Jul 2023 22:02:24 +0000 (UTC)
Date: Mon, 24 Jul 2023 16:02:24 -0600
To: morpheus\_postfix\_user\_1@morpheus.xyz
From: morpheus\_postfix\_user\_2@morpheus.xyz
Subject: \[Filtered by Morpheus] : test Mon, 24 Jul 2023 16:02:24 -0600
Message-Id: <20230724160224.1313265@xxx>
X-Mailer: swaks v20190914.0 jetmore.org/john/code/swaks/

This is a test mailing
```

And we see our test message, now with a `Subject` line that indicates it has been filtered by Morpheus.

## Add Custom Intents

Adding a new intent model to the workflow involves two steps:

1. First, you need to add the intent model configuration to the intent\_conf.yaml file. Here's an example configuration snippet:

&#x20;   ```yaml
    available\_intents:
    ...
    intent\_crypto:
        intent: intent\_new
        model\_path: ./models/intent/new
        batch\_size: 500
    ```

2. Update the run file to include the new intent in the list of available intent choices.
3. After adding the configuration, include the newly added intent when executing the run command. Here's an example of how to include it in the command:

&#x20;   ```bash
        python phishing\_inference\_kafka.py \\
            --log\_level INFO \\
            --intent money \\
            --intent banking \\
            --intent crypto \\
            --intent new \\
            ...
    ```

## Troubleshooting

To troubleshoot the exceptions, run the workflow in DEBUG mode and include the `raise\_on\_failure` flag when running the pipeline. This will provide the stacktrace where it's getting failed. Here is an example command to run the workflow with the mentioned options:

```bash
python phishing\_inference\_kafka.py \\
    --log\_level INFO \\
    --intent money \\
    --intent banking \\
    --intent crypto \\
    --model\_name phishing.onnx \\
    --bootstrap\_servers kafka:19092 \\
    --input\_topic spear\_phishing\_input \\
    --group\_id morpheus \\
    --sender\_sketch\_db\_driver\_name postgresql+psycopg2 \\
    --sender\_sketch\_db\_host db \\
    --sender\_sketch\_db\_password password \\
    --sender\_sketch\_db\_port 5432 \\
    --sender\_sketch\_db\_username user \\
    --sender\_sketch\_db\_database\_name mydatabase \\
    --output\_topic spear\_phishing\_output \\
    --raise\_on\_failure
```

### Prior Intent Key Exception

In an instance where a new intent, `personal`, has been introduced to the workflow, but the database's sketch table lacks the `prior\_intent\_personal` column, the workflow will encounter an error, resulting in the following exception.
To resolve this issue, you can create the required column by executing the following command.

```
File "/opt/conda/envs/morpheus/lib/python3.10/site-packages/pandas/core/frame.py", line 3458, in \_\_getitem\_\_
  indexer = self.columns.get\_loc(key)
File "/opt/conda/envs/morpheus/lib/python3.10/site-packages/pandas/core/indexes/base.py", line 3363, in get\_loc
  raise KeyError(key) from err
KeyError: 'prior\_intent\_personal'
```

```
python ./scripts/db\_helper.py \\
    --db\_host db \\
    --db\_port 5432 \\
    --db\_name mydatabase \\
    --db\_dialect postgresql \\
    create-column \\
    --column prior\_intent\_personal \\
    --column\_type INT \\
    --default\_value 0 \\
    --table sender\_meta
```

## Access Sketch tables

If any errors occur, you can manually verify the Sketch tables in the database using the following commands in Postgres:

Attach to `db` docker container by opening a new terminal window and execute the following command from the `spear\_phishing` root:

```bash
docker compose exec db bash
```

After attaching the container, run the following command to access the psql command-line interface:

```bash
psql -U user -d mydatabase
```

List available tables:

```bash
mydatabase=# \\dt

           List of relations
 Schema |     Name      | Type  | Owner
--------+---------------+-------+-------
 public | sender\_meta   | table | user
 public | sender\_syntax | table | user
 public | sender\_time   | table | user
(3 rows)
```



## Executing Tests in Morpheus Conda environment

For more information on how to build Morpheus Conda environment can be found [here](https://github.com/nv-morpheus/Morpheus/blob/branch-23.11/docs/source/developer_guide/contributing.md)

To execute the tests in the Morpheus Conda environment, follow these steps from the `spear\_phishing` root:

1. Install the prerequisite dependencies:

&#x20;   ```bash
    mamba env update -f ./conda/env\_dev.yml
    ```

2. Start the MLflow server (if not already running) with the following command:

&#x20;   ```bash
    docker compose up -d mlflow
    ```

3. Run the tests:

&#x20;   ```bash
    pytest
    ```

4. To tear down the MLflow server, you can use the following command:

&#x20;   ```bash
    docker compose down
    ```
