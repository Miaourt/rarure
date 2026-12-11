FROM docker.io/library/node:26-trixie-slim AS node
FROM ghcr.io/mastodon/mastodon:v5.0.1 AS customized

USER root
COPY patchs/ /opt/mastodon/

# 21043 in hex is 0x5233, 0x52 is R and 0x33 is 3, "R3", I'm so funny...
ARG MAX_STATUS_LENGTH=21043

RUN set -eu; \
    validator=app/validators/status_length_validator.rb; \
    selectors=app/javascript/mastodon/features/compose/components/selectors.ts; \
    composer=app/javascript/mastodon/reducers/slices/composer.ts; \
    grep -Fxq '  MAX_CHARS = 500' "$validator"; \
    grep -Fq 'max: maxChars ?? 500,' "$selectors"; \
    grep -Fq 'max_characters ?? 500;' "$composer"; \
    sed -i "s/^  MAX_CHARS = 500$/  MAX_CHARS = ${MAX_STATUS_LENGTH}/" "$validator"; \
    sed -i "s/max: maxChars ?? 500,/max: maxChars ?? ${MAX_STATUS_LENGTH},/" "$selectors"; \
    sed -i "s/max_characters ?? 500;/max_characters ?? ${MAX_STATUS_LENGTH};/" "$composer"

RUN set -eu; \
    logo=app/javascript/mastodon/components/logo.tsx; \
    grep -Fq "aria-label='Mastodon'" "$logo"; \
    grep -Fq "alt='Mastodon'" "$logo"; \
    grep -Fxq 'default:' config/themes.yml; \
    sed -i "s/aria-label='Mastodon'/aria-label='RaRu.Re'/; s/alt='Mastodon'/alt='RaRu.Re'/" "$logo"; \
    sed -i '1iRaRuRe: styles/rarure.scss' config/themes.yml

FROM customized AS assets
COPY --from=node /usr/local/bin/ /usr/local/bin/
COPY --from=node /usr/local/lib/node_modules/ /usr/local/lib/node_modules/
RUN npm install --global corepack \
    && yarn workspaces focus --production @mastodon/mastodon \
    && rm -rf public/assets public/packs \
    && SECRET_KEY_BASE_DUMMY=1 bundle exec rails assets:precompile

FROM customized
RUN rm -rf public/assets public/packs
COPY --from=assets /opt/mastodon/public/assets/ public/assets/
COPY --from=assets /opt/mastodon/public/packs/ public/packs/
ENV SOURCE_BASE_URL=https://github.com/Miaourt/rarure
USER mastodon
