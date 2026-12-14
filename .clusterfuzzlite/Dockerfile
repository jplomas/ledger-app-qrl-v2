FROM ghcr.io/ledgerhq/ledger-app-builder/ledger-app-builder-lite@sha256:ca7b861e3ba8c1448ed7a4aeec115ef8c2fd866fc1521127363c15b4318c5391 AS lite_builder

# Base image with clang toolchain
FROM gcr.io/oss-fuzz-base/base-builder@sha256:15b76a159feea3dd1e05f0b9e6ebdd3417728f0649646af68dc3bbb719388df1

# Copy the project's source code.
COPY . $SRC/app-boilerplate
COPY --from=lite_builder /opt/ledger-secure-sdk $SRC/app-boilerplate/BOLOS_SDK

# Working directory for build.sh
WORKDIR $SRC/app-boilerplate

# Copy build.sh into $SRC dir.
COPY ./.clusterfuzzlite/build.sh $SRC/
