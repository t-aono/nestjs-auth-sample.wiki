
### 概要
NestJS に Prisma を導入して認証機能を実装した際のサンプルコード


### 動作手順

.envファイルの作成
```
DATABASE_URL="postgresql://dbuser:dbpass@localhost:5434/sampledb?schema=public"
JWT_SECRET="secret1234"
```

パッケージインストール
```
npm i
```

コンテナ起動
```
docker-compose up -d
```

DBマイグレート
```
npx prisma migrate dev
```