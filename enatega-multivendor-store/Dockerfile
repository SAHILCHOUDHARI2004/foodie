# Dev-server container for the Expo/React Native restaurant/store app.
# NOTE: This does NOT produce an installable APK/IPA — Docker can't build native
# mobile binaries. Use this container to run the Expo dev server (Metro) so the
# whole team gets an identical Node/Expo CLI environment; scan the QR code with
# Expo Go, or connect an emulator, from your host machine.
FROM node:20-bullseye

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps
COPY . .

# Metro bundler + Expo dev tools ports
EXPOSE 8081 19000 19001 19002

ENV EXPO_DEVTOOLS_LISTEN_ADDRESS=0.0.0.0
ENV REACT_NATIVE_PACKAGER_HOSTNAME=0.0.0.0

CMD ["npx", "expo", "start", "--lan"]
