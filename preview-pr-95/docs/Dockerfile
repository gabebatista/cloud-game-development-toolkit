FROM squidfunk/mkdocs-material:9.8.3@sha256:997ad15d443d1b1326f401a91d373d65bef2b197d3c8c677d4498125db69841f
COPY requirements.txt ./
ARG VERSION ALIAS
ENV VERSION=$VERSION ALIAS=$ALIAS
RUN pip install -U -r requirements.txt
WORKDIR /docs
