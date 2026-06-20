ARG NODE_VERSION="22"

# 1단계: 내 GitHub 소스 코드 저장소에서 코드 가져와 빌드
FROM node:${NODE_VERSION}-alpine AS build
RUN apk add --no-cache git
WORKDIR /build
# 수정한 소스 코드가 저장되어 있는 저장소 주소입니다.
RUN git clone -b main https://github.com/Hyunjinss/home-assistant-matter-hub-main.git .
RUN corepack enable && pnpm install --no-frozen-lockfile
RUN pnpm run build

# 2단계: 실행 환경 이미지 작성
FROM node:${NODE_VERSION}-alpine AS nodebuild
FROM ghcr.io/hassio-addons/base:18.2.1

RUN apk add --no-cache libstdc++ bash
COPY --from=nodebuild /usr/local/bin/node /usr/local/bin/
COPY --from=nodebuild /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN \
    ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm && \
    ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx && \
    ln -s ../lib/node_modules/corepack/dist/corepack.js /usr/local/bin/corepack
RUN corepack enable

ENV SUPERVISOR_TOKEN=""
VOLUME /config

# 빌드된 패키지를 1단계에서 가져와서 설치
COPY --from=build /build/apps/home-assistant-matter-hub/package.tgz /install/package.tgz
RUN npm install -g /install/package.tgz && rm -rf /install

# 엔트리포인트 복사 및 권한 지정
COPY --from=build /build/apps/home-assistant-matter-hub/addon.docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

CMD /docker-entrypoint.sh
