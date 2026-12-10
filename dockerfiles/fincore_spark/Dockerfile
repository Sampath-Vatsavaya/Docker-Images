# # Bank Balance Forecasting - Spark 4.1.4 runtime
# # Apache Spark 4.1.4 / Java 21 / Scala 2.13

# FROM spark:4.1.4-java21-python3

# USER root

# ARG DELTA_VERSION=4.4.1
# ARG DELTA_SPARK_ARTIFACT=delta-spark_4.1_2.13
# ARG AVATICA_VERSION=1.29.0
# ARG ORACLE_JDBC_VERSION=23.2.0.0

# ENV SPARK_HOME=/opt/spark \
#     PYTHONUNBUFFERED=1 \
#     PYTHONDONTWRITEBYTECODE=1 \
#     PIP_NO_CACHE_DIR=1 \
#     PATH=/opt/spark/bin:/opt/spark/sbin:${PATH}

# RUN apt-get update && \
#     apt-get install -y --no-install-recommends \
#         ca-certificates curl tini \
#         libkrb5-3 libsasl2-2 libsasl2-modules \
#         libsasl2-modules-gssapi-mit \
#     && rm -rf /var/lib/apt/lists/*

# COPY requirements.txt /tmp/requirements.txt
# RUN python3 -m pip install --upgrade pip setuptools wheel && \
#     python3 -m pip install --no-cache-dir -r /tmp/requirements.txt && \
#     rm -f /tmp/requirements.txt

# # Delta 4.4.1 publishes a Spark 4.1 / Scala 2.13-specific artifact.
# # Do not use the older generic delta-spark_2.13 coordinate here.
# RUN set -eux; \
#     mkdir -p "${SPARK_HOME}/jars"; \
#     curl --fail --location --retry 5 --retry-delay 2 \
#       "https://repo.maven.apache.org/maven2/io/delta/${DELTA_SPARK_ARTIFACT}/${DELTA_VERSION}/${DELTA_SPARK_ARTIFACT}-${DELTA_VERSION}.jar" \
#       -o "${SPARK_HOME}/jars/${DELTA_SPARK_ARTIFACT}-${DELTA_VERSION}.jar"; \
#     curl --fail --location --retry 5 --retry-delay 2 \
#       "https://repo.maven.apache.org/maven2/io/delta/delta-storage/${DELTA_VERSION}/delta-storage-${DELTA_VERSION}.jar" \
#       -o "${SPARK_HOME}/jars/delta-storage-${DELTA_VERSION}.jar"; \
#     curl --fail --location --retry 5 --retry-delay 2 \
#       curl --fail --location --retry 5 --retry-delay 2 \
#         "https://repo.maven.apache.org/maven2/org/apache/calcite/avatica/avatica/${AVATICA_VERSION}/avatica-${AVATICA_VERSION}.jar" \
#         -o "${SPARK_HOME}/jars/avatica-${AVATICA_VERSION}.jar" \
#     curl --fail --location --retry 5 --retry-delay 2 \
#       "https://repo.maven.apache.org/maven2/com/oracle/database/jdbc/ojdbc8/${ORACLE_JDBC_VERSION}/ojdbc8-${ORACLE_JDBC_VERSION}.jar" \
#       -o "${SPARK_HOME}/jars/ojdbc8-${ORACLE_JDBC_VERSION}.jar"; \
#     chmod 0644 "${SPARK_HOME}/jars/"*.jar

# RUN mkdir -p /opt/spark/work-dir /opt/spark/logs /app && \
#     chown -R 185:0 /opt/spark /app && \
#     chmod -R g=u /opt/spark /app

# WORKDIR /app
# COPY . .
# RUN python3 - <<'PY'
# import pyspark, delta, numpy, pandas, pyarrow, sklearn, statsforecast, oracledb
# assert pyspark.__version__ == "4.1.4", pyspark.__version__
# print("PySpark:", pyspark.__version__)
# print("NumPy:", numpy.__version__)
# print("Pandas:", pandas.__version__)
# print("PyArrow:", pyarrow.__version__)
# print("scikit-learn:", sklearn.__version__)
# print("StatsForecast:", statsforecast.__version__)
# print("python-oracledb:", oracledb.__version__)
# print("Delta Python package: imported successfully")
# PY

# USER 185


# Bank Balance Forecasting - Spark 4.1.4 runtime
# Apache Spark 4.1.4 / Java 21 / Scala 2.13

FROM spark:4.1.4-java21-python3

USER root

ARG DELTA_VERSION=4.4.1
ARG DELTA_SPARK_ARTIFACT=delta-spark_4.1_2.13
ARG AVATICA_VERSION=1.29.0
ARG ORACLE_JDBC_VERSION=23.2.0.0

ENV SPARK_HOME=/opt/spark \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PATH=/opt/spark/bin:/opt/spark/sbin:${PATH}

# OS dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        tini \
        libkrb5-3 \
        libsasl2-2 \
        libsasl2-modules \
        libsasl2-modules-gssapi-mit \
    && rm -rf /var/lib/apt/lists/*

# Python dependencies
COPY requirements.txt /tmp/requirements.txt

RUN python3 -m pip install --upgrade pip setuptools wheel && \
    python3 -m pip install --no-cache-dir -r /tmp/requirements.txt && \
    rm -f /tmp/requirements.txt

# Java dependencies: Delta, Avatica and Oracle JDBC
RUN set -eux; \
    mkdir -p "${SPARK_HOME}/jars"; \
    curl --fail --location --retry 5 --retry-delay 2 \
      "https://repo.maven.apache.org/maven2/io/delta/${DELTA_SPARK_ARTIFACT}/${DELTA_VERSION}/${DELTA_SPARK_ARTIFACT}-${DELTA_VERSION}.jar" \
      -o "${SPARK_HOME}/jars/${DELTA_SPARK_ARTIFACT}-${DELTA_VERSION}.jar"; \
    curl --fail --location --retry 5 --retry-delay 2 \
      "https://repo.maven.apache.org/maven2/io/delta/delta-storage/${DELTA_VERSION}/delta-storage-${DELTA_VERSION}.jar" \
      -o "${SPARK_HOME}/jars/delta-storage-${DELTA_VERSION}.jar"; \
    curl --fail --location --retry 5 --retry-delay 2 \
      "https://repo.maven.apache.org/maven2/org/apache/calcite/avatica/avatica/${AVATICA_VERSION}/avatica-${AVATICA_VERSION}.jar" \
      -o "${SPARK_HOME}/jars/avatica-${AVATICA_VERSION}.jar"; \
    curl --fail --location --retry 5 --retry-delay 2 \
      "https://repo.maven.apache.org/maven2/com/oracle/database/jdbc/ojdbc8/${ORACLE_JDBC_VERSION}/ojdbc8-${ORACLE_JDBC_VERSION}.jar" \
      -o "${SPARK_HOME}/jars/ojdbc8-${ORACLE_JDBC_VERSION}.jar"; \
    chmod 0644 "${SPARK_HOME}/jars/"*.jar

# Application directories and permissions
RUN mkdir -p /opt/spark/work-dir /opt/spark/logs /app && \
    chown -R 185:0 /opt/spark /app && \
    chmod -R g=u /opt/spark /app

WORKDIR /app

COPY . .

# Python dependency validation
RUN python3 - <<'PY'
import pyspark
import delta
import numpy
import pandas
import pyarrow
import sklearn
import statsforecast
import oracledb

assert pyspark.__version__ == "4.1.4", pyspark.__version__

print("PySpark:", pyspark.__version__)
print("NumPy:", numpy.__version__)
print("Pandas:", pandas.__version__)
print("PyArrow:", pyarrow.__version__)
print("scikit-learn:", sklearn.__version__)
print("StatsForecast:", statsforecast.__version__)
print("python-oracledb:", oracledb.__version__)
print("Delta Python package: imported successfully")
PY

USER 185