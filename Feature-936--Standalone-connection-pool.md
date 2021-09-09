# Feature 936  Standalone connection pool
 - Status: Design
 - Author: Jianxiang Ran
 - Co-author: Rocky Jin
 - Discussion: https://github.com/lf-edge/ekuiper/issues/936

## Requirement
## Motivation
As data process middleware, eKuiper must exchange data with other entities. In eKuiper, we have ``Source`` and ``Sink`` to do the data input and output work. Both ``Source`` and ``Sink`` need think about data transport and authentication with other entities, for example eKuiper needs get raw data from mqtt broker, after processing, it needs send out the processed data to a HTTP Server. In this case, ``Source`` needs do the mqtt connection and authentication work, as for the ``Sink``, it needs do the http connection and authentication work.

However, in some cases both ``Source`` and ``Sink`` are the same type, which means eKuiper can only set up a conneciton which ``Source`` and ``Sink`` can reuse. Here are two examples:
 - mqtt source and mqtt sink across all rules may want to use the same mqtt connection.
 - There is no way for EdgeX sink to connect to secure redis. This could be a way to reuse the connection with source 