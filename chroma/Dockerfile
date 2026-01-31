FROM python:3.12
USER root

RUN apt-get update
RUN apt-get -y install locales && \
    localedef -f UTF-8 -i ja_JP ja_JP.UTF-8

ENV LANG=ja_JP.UTF-8
ENV LANGUAGE=ja_JP:ja
ENV LC_ALL=ja_JP.UTF-8
ENV TZ=JST-9
ENV TERM=xterm

RUN useradd -m rag
USER rag
WORKDIR /home/rag

ENV RUST_VERSION=stable
# install the 'rust' environment
RUN curl https://sh.rustup.rs -sSf | sh -s -- -y --default-toolchain ${RUST_VERSION}
# setup the 'path' to 'cargo'
ENV PATH=$PATH:$HOME/.cargo/bin



RUN pip install --upgrade pip
RUN pip install chromadb

# RUN python -m pip install jupyterlab
# RUN python -m pip install langchain databricks-feature-engineering

CMD ["/bin/bash"]
