# Dev Container image for End Side Out (Rails 8.1 / Ruby 4.0.0).
# Matches .ruby-version (4.0.0). Adds Node (importmap/tailwind), Firefox + geckodriver
# for the Selenium headless-firefox system tests, and the native libs the gems need
# (libvips for image_processing, sqlite3, libyaml for psych).
ARG RUBY_VERSION=4.0.0
FROM docker.io/library/ruby:${RUBY_VERSION}-slim

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    BUNDLE_PATH=/usr/local/bundle

# Base + build packages, plus runtime libs (libvips, sqlite3) and Firefox for system tests.
RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
      build-essential git curl ca-certificates gnupg pkg-config \
      libvips sqlite3 libsqlite3-dev libyaml-dev \
      firefox-esr \
      fonts-liberation libgtk-3-0 libasound2 libdbus-glib-1-2 libx11-xcb1 \
      xvfb procps && \
    rm -rf /var/lib/apt/lists/*

# Node 20 (Rails importmap audit + tailwindcss-rails toolchain helpers).
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install --no-install-recommends -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# geckodriver for Selenium/Firefox (Capybara system tests). Pinned, arch-aware.
ARG GECKODRIVER_VERSION=0.36.0
RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
      amd64) gd_arch="linux64" ;; \
      arm64) gd_arch="linux-aarch64" ;; \
      *) echo "unsupported arch $arch" >&2; exit 1 ;; \
    esac; \
    curl -fsSL "https://github.com/mozilla/geckodriver/releases/download/v${GECKODRIVER_VERSION}/geckodriver-v${GECKODRIVER_VERSION}-${gd_arch}.tar.gz" \
      -o /tmp/geckodriver.tar.gz; \
    tar -xzf /tmp/geckodriver.tar.gz -C /usr/local/bin; \
    chmod +x /usr/local/bin/geckodriver; \
    rm /tmp/geckodriver.tar.gz; \
    geckodriver --version

WORKDIR /workspace
