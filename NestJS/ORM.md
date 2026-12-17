# TypeORM

تنظیم در app.module

```ts
@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],

      useFactory: (config: ConfigService) => ({
        type: 'postgres',

        host: config.getOrThrow('HOST_DB'),

        port: Number(config.getOrThrow('PORT_DB')),

        username: config.getOrThrow('USERNAME_DB'),

        password: config.getOrThrow('PASSWORD_DB'),

        database: config.getOrThrow('DATABASE_DB'),

        entities: [import.meta.dirname + '/**/*.entity{.ts,.js}'],

        synchronize: config.get('NODE_ENV') === 'development',
      }),
    }),
  ],
})
export class AppModule implements NestModule {}
```

داخل ماژولی که بخای ازش استفاده کنی اول باید اون جدول رو ایمپورت کنی

```ts
@Module({
  imports: [TypeOrmModule.forFeature([Table1, Table2])],

  controllers: [AuthController],

  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

داخل سرویس بخای استفاده کنی باید اول تزریق کنی ریپو رو

```ts
@Injectable()
export class AuthService {
  constructor(
    @InjectRepository(Table1) private readonly table1Repo: Repository<Table1>,
    @InjectRepository(Table2) private readonly table2Repo: Repository<Table2>
  ) {}

  // methods...
}
```

# Drizzle ORM

```ts
import { DrizzleModule } from '@nestjs/drizzle';
import { drizzle } from 'drizzle-orm/node-postgres';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),

    DrizzleModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],

      useFactory: (configService: ConfigService) => ({
        drizzle,

        connection: {
          host: configService.getOrThrow('HOST_DB'),
          port: Number(configService.getOrThrow('PORT_DB')),
          user: configService.getOrThrow('USERNAME_DB'),
          password: configService.getOrThrow('PASSWORD_DB'),
          database: configService.getOrThrow('DATABASE_DB'),
        },
      }),
    }),

    UsersModule,
    ProductsModule,
  ],
})
export class AppModule {}
```

> service

فقط کافیه دیتابیس رو به سرویس تزریق کنیم

```ts
import { InjectDrizzle } from '@nestjs/drizzle';
import { eq } from 'drizzle-orm';
import type { NodePgDatabase } from 'drizzle-orm/node-postgres';

@Injectable()
export class UsersService {
  constructor(@InjectDrizzle() private readonly db: NodePgDatabase) {}

  findAll() {
    return this.db.select().from(users);
  }

  async findOne(id) {
    const [user] = await this.db.select().from(users).where(eq(users.id, id));

    return user;
  }

  async create(user) {
    const [createdUser] = await this.db.insert(users).values(user).returning();

    return createdUser;
  }
}
```

> drizzle.config.ts

```ts
import 'dotenv/config';
import { defineConfig } from 'drizzle-kit';

const connectionString = [
  'postgresql://',
  encodeURIComponent(process.env.USERNAME_DB!),
  ':',
  encodeURIComponent(process.env.PASSWORD_DB!),
  '@',
  process.env.HOST_DB,
  ':',
  process.env.PORT_DB,
  '/',
  process.env.DATABASE_DB,
].join('');

export default defineConfig({
  schema: './src/**/*.schema.ts',
  out: './drizzle',
  dialect: 'postgresql',

  dbCredentials: {
    url: connectionString,
  },
});
```
