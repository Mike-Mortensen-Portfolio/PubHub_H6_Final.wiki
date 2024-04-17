```sql
USE master
CREATE database PubHub
GO
USE PubHub
IF OBJECT_ID(N'[__EFMigrationsHistory]') IS NULL
BEGIN
    CREATE TABLE [__EFMigrationsHistory] (
        [MigrationId] nvarchar(150) NOT NULL,
        [ProductVersion] nvarchar(32) NOT NULL,
        CONSTRAINT [PK___EFMigrationsHistory] PRIMARY KEY ([MigrationId])
    );
END;
GO

BEGIN TRANSACTION;
GO

CREATE TABLE [AccessTypes] (
    [AccessTypeId] uniqueidentifier NOT NULL,
    [Name] nvarchar(max) NOT NULL,
    CONSTRAINT [PK_AccessTypes] PRIMARY KEY ([AccessTypeId])
);
GO

CREATE TABLE [AccountTypes] (
    [AccountTypeId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_AccountTypes] PRIMARY KEY ([AccountTypeId])
);
GO

CREATE TABLE [Authors] (
    [AuthorId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_Authors] PRIMARY KEY ([AuthorId])
);
GO

CREATE TABLE [ContentTypes] (
    [ContentTypeId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_ContentTypes] PRIMARY KEY ([ContentTypeId])
);
GO

CREATE TABLE [Genres] (
    [GenreId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_Genres] PRIMARY KEY ([GenreId])
);
GO

CREATE TABLE [Roles] (
    [Id] uniqueidentifier NOT NULL,
    [Name] nvarchar(256) NULL,
    [NormalizedName] nvarchar(256) NULL,
    [ConcurrencyStamp] nvarchar(max) NULL,
    CONSTRAINT [PK_Roles] PRIMARY KEY ([Id])
);
GO

CREATE TABLE [Accounts] (
    [AccountId] uniqueidentifier NOT NULL,
    [AccountTypeId] uniqueidentifier NOT NULL,
    [Email] nvarchar(256) NOT NULL,
    [NormalizedEmail] nvarchar(256) NOT NULL,
    [UserName] nvarchar(256) NOT NULL,
    [NormalizedUserName] nvarchar(256) NOT NULL,
    [LastSignIn] datetime2 NULL,
    [DeletedDate] datetime2 NULL,
    [EmailConfirmed] bit NOT NULL,
    [PasswordHash] nvarchar(max) NULL,
    [SecurityStamp] nvarchar(max) NULL,
    [ConcurrencyStamp] nvarchar(max) NULL,
    [PhoneNumber] nvarchar(max) NULL,
    [PhoneNumberConfirmed] bit NOT NULL,
    [TwoFactorEnabled] bit NOT NULL,
    [LockoutEnd] datetimeoffset NULL,
    [LockoutEnabled] bit NOT NULL,
    [AccessFailedCount] int NOT NULL,
    CONSTRAINT [PK_Accounts] PRIMARY KEY ([AccountId]),
    CONSTRAINT [FK_Accounts_AccountTypes_AccountTypeId] FOREIGN KEY ([AccountTypeId]) REFERENCES [AccountTypes] ([AccountTypeId]) ON DELETE NO ACTION
);
GO

CREATE TABLE [RoleClaims] (
    [Id] int NOT NULL IDENTITY,
    [RoleId] uniqueidentifier NOT NULL,
    [ClaimType] nvarchar(max) NULL,
    [ClaimValue] nvarchar(max) NULL,
    CONSTRAINT [PK_RoleClaims] PRIMARY KEY ([Id]),
    CONSTRAINT [FK_RoleClaims_Roles_RoleId] FOREIGN KEY ([RoleId]) REFERENCES [Roles] ([Id]) ON DELETE CASCADE
);
GO

CREATE TABLE [AccountClaims] (
    [Id] int NOT NULL IDENTITY,
    [UserId] uniqueidentifier NOT NULL,
    [ClaimType] nvarchar(max) NULL,
    [ClaimValue] nvarchar(max) NULL,
    CONSTRAINT [PK_AccountClaims] PRIMARY KEY ([Id]),
    CONSTRAINT [FK_AccountClaims_Accounts_UserId] FOREIGN KEY ([UserId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [AccountLogins] (
    [LoginProvider] nvarchar(450) NOT NULL,
    [ProviderKey] nvarchar(450) NOT NULL,
    [ProviderDisplayName] nvarchar(max) NULL,
    [AccountId] uniqueidentifier NOT NULL,
    CONSTRAINT [PK_AccountLogins] PRIMARY KEY ([LoginProvider], [ProviderKey]),
    CONSTRAINT [FK_AccountLogins_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [AccountRefreshTokens] (
    [AccountId] uniqueidentifier NOT NULL,
    [Value] nvarchar(450) NOT NULL,
    [Expiration] datetime2 NOT NULL,
    CONSTRAINT [PK_AccountRefreshTokens] PRIMARY KEY ([AccountId], [Value]),
    CONSTRAINT [FK_AccountRefreshTokens_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [AccountRoles] (
    [UserId] uniqueidentifier NOT NULL,
    [RoleId] uniqueidentifier NOT NULL,
    CONSTRAINT [PK_AccountRoles] PRIMARY KEY ([UserId], [RoleId]),
    CONSTRAINT [FK_AccountRoles_Accounts_UserId] FOREIGN KEY ([UserId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE,
    CONSTRAINT [FK_AccountRoles_Roles_RoleId] FOREIGN KEY ([RoleId]) REFERENCES [Roles] ([Id]) ON DELETE CASCADE
);
GO

CREATE TABLE [AccountTokens] (
    [AccountId] uniqueidentifier NOT NULL,
    [LoginProvider] nvarchar(450) NOT NULL,
    [Name] nvarchar(450) NOT NULL,
    [Value] nvarchar(max) NULL,
    CONSTRAINT [PK_AccountTokens] PRIMARY KEY ([AccountId], [LoginProvider], [Name]),
    CONSTRAINT [FK_AccountTokens_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [Operators] (
    [OperatorId] uniqueidentifier NOT NULL,
    [AccountId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    [Surname] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_Operators] PRIMARY KEY ([OperatorId]),
    CONSTRAINT [FK_Operators_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [Publishers] (
    [PublisherId] uniqueidentifier NOT NULL,
    [AccountId] uniqueidentifier NULL,
    [Name] nvarchar(128) NOT NULL,
    CONSTRAINT [PK_Publishers] PRIMARY KEY ([PublisherId]),
    CONSTRAINT [FK_Publishers_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE SET NULL
);
GO

CREATE TABLE [Users] (
    [UserId] uniqueidentifier NOT NULL,
    [AccountId] uniqueidentifier NOT NULL,
    [Name] nvarchar(128) NOT NULL,
    [Surname] nvarchar(128) NOT NULL,
    [Birthday] date NOT NULL,
    CONSTRAINT [PK_Users] PRIMARY KEY ([UserId]),
    CONSTRAINT [FK_Users_Accounts_AccountId] FOREIGN KEY ([AccountId]) REFERENCES [Accounts] ([AccountId]) ON DELETE CASCADE
);
GO

CREATE TABLE [Books] (
    [BookId] uniqueidentifier NOT NULL,
    [ContentTypeId] uniqueidentifier NOT NULL,
    [PublisherId] uniqueidentifier NOT NULL,
    [Title] nvarchar(256) NOT NULL,
    [Summary] nvarchar(1024) NOT NULL,
    [CoverImageUri] nvarchar(max) NULL,
    [BookContentUri] nvarchar(max) NOT NULL,
    [PublicationDate] date NOT NULL,
    [Length] float NOT NULL,
    [IsHidden] bit NOT NULL,
    CONSTRAINT [PK_Books] PRIMARY KEY ([BookId]),
    CONSTRAINT [FK_Books_ContentTypes_ContentTypeId] FOREIGN KEY ([ContentTypeId]) REFERENCES [ContentTypes] ([ContentTypeId]) ON DELETE NO ACTION,
    CONSTRAINT [FK_Books_Publishers_PublisherId] FOREIGN KEY ([PublisherId]) REFERENCES [Publishers] ([PublisherId]) ON DELETE NO ACTION
);
GO

CREATE TABLE [BookAuthors] (
    [BookId] uniqueidentifier NOT NULL,
    [AuthorId] uniqueidentifier NOT NULL,
    CONSTRAINT [PK_BookAuthors] PRIMARY KEY ([BookId], [AuthorId]),
    CONSTRAINT [FK_BookAuthors_Authors_AuthorId] FOREIGN KEY ([AuthorId]) REFERENCES [Authors] ([AuthorId]) ON DELETE CASCADE,
    CONSTRAINT [FK_BookAuthors_Books_BookId] FOREIGN KEY ([BookId]) REFERENCES [Books] ([BookId]) ON DELETE CASCADE
);
GO

CREATE TABLE [BookGenres] (
    [BookId] uniqueidentifier NOT NULL,
    [GenreId] uniqueidentifier NOT NULL,
    CONSTRAINT [PK_BookGenres] PRIMARY KEY ([BookId], [GenreId]),
    CONSTRAINT [FK_BookGenres_Books_BookId] FOREIGN KEY ([BookId]) REFERENCES [Books] ([BookId]) ON DELETE CASCADE,
    CONSTRAINT [FK_BookGenres_Genres_GenreId] FOREIGN KEY ([GenreId]) REFERENCES [Genres] ([GenreId]) ON DELETE CASCADE
);
GO

CREATE TABLE [UserBooks] (
    [UserBookId] uniqueidentifier NOT NULL,
    [BookId] uniqueidentifier NOT NULL,
    [UserId] uniqueidentifier NULL,
    [AccessTypeId] uniqueidentifier NOT NULL,
    [ProgressInProcent] real NOT NULL,
    [AcquireDate] datetime2 NOT NULL,
    CONSTRAINT [PK_UserBooks] PRIMARY KEY ([UserBookId]),
    CONSTRAINT [FK_UserBooks_AccessTypes_AccessTypeId] FOREIGN KEY ([AccessTypeId]) REFERENCES [AccessTypes] ([AccessTypeId]) ON DELETE NO ACTION,
    CONSTRAINT [FK_UserBooks_Books_BookId] FOREIGN KEY ([BookId]) REFERENCES [Books] ([BookId]) ON DELETE CASCADE,
    CONSTRAINT [FK_UserBooks_Users_UserId] FOREIGN KEY ([UserId]) REFERENCES [Users] ([UserId]) ON DELETE SET NULL
);
GO

CREATE INDEX [IX_AccountClaims_UserId] ON [AccountClaims] ([UserId]);
GO

CREATE INDEX [IX_AccountLogins_AccountId] ON [AccountLogins] ([AccountId]);
GO

CREATE INDEX [IX_AccountRoles_RoleId] ON [AccountRoles] ([RoleId]);
GO

CREATE INDEX [EmailIndex] ON [Accounts] ([NormalizedEmail]);
GO

CREATE INDEX [IX_Accounts_AccountTypeId] ON [Accounts] ([AccountTypeId]);
GO

CREATE UNIQUE INDEX [IX_Accounts_Email] ON [Accounts] ([Email]);
GO

CREATE UNIQUE INDEX [UserNameIndex] ON [Accounts] ([NormalizedUserName]);
GO

CREATE INDEX [IX_BookAuthors_AuthorId] ON [BookAuthors] ([AuthorId]);
GO

CREATE INDEX [IX_BookGenres_GenreId] ON [BookGenres] ([GenreId]);
GO

CREATE INDEX [IX_Books_ContentTypeId] ON [Books] ([ContentTypeId]);
GO

CREATE INDEX [IX_Books_PublisherId] ON [Books] ([PublisherId]);
GO

CREATE UNIQUE INDEX [IX_Operators_AccountId] ON [Operators] ([AccountId]);
GO

CREATE UNIQUE INDEX [IX_Publishers_AccountId] ON [Publishers] ([AccountId]) WHERE [AccountId] IS NOT NULL;
GO

CREATE INDEX [IX_RoleClaims_RoleId] ON [RoleClaims] ([RoleId]);
GO

CREATE UNIQUE INDEX [RoleNameIndex] ON [Roles] ([NormalizedName]) WHERE [NormalizedName] IS NOT NULL;
GO

CREATE INDEX [IX_UserBooks_AccessTypeId] ON [UserBooks] ([AccessTypeId]);
GO

CREATE INDEX [IX_UserBooks_BookId] ON [UserBooks] ([BookId]);
GO

CREATE INDEX [IX_UserBooks_UserId] ON [UserBooks] ([UserId]);
GO

CREATE UNIQUE INDEX [IX_Users_AccountId] ON [Users] ([AccountId]);
GO

INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
VALUES (N'20240416112431_Initial', N'8.0.3');
GO

COMMIT;
GO

BEGIN TRANSACTION;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccessTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[AccessTypes]'))
    SET IDENTITY_INSERT [AccessTypes] ON;
INSERT INTO [AccessTypes] ([AccessTypeId], [Name])
VALUES ('19fe08ed-e16b-88e4-8632-018ee6a70583', N'Borrower'),
('a2e4ee8e-f9fa-8503-8631-018ee6a70583', N'Subscriber'),
('d8684ddb-25b4-802b-8633-018ee6a70583', N'Expired'),
('ed9e0588-ec9d-8128-8630-018ee6a70583', N'Owner');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccessTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[AccessTypes]'))
    SET IDENTITY_INSERT [AccessTypes] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccountTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[AccountTypes]'))
    SET IDENTITY_INSERT [AccountTypes] ON;
INSERT INTO [AccountTypes] ([AccountTypeId], [Name])
VALUES ('69d8cb70-da6c-8d69-8634-018ee6a70583', N'User'),
('898f9a3a-e0bd-85ab-8636-018ee6a70583', N'Operator'),
('9b7de9c4-8bb4-8893-8637-018ee6a70583', N'Suspended'),
('a321a671-396d-8850-8635-018ee6a70583', N'Publisher');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccountTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[AccountTypes]'))
    SET IDENTITY_INSERT [AccountTypes] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AuthorId', N'Name') AND [object_id] = OBJECT_ID(N'[Authors]'))
    SET IDENTITY_INSERT [Authors] ON;
INSERT INTO [Authors] ([AuthorId], [Name])
VALUES ('967d8335-aca6-8ed7-8632-018ee6a70661', N'Jhon Doe'),
('c9050d9a-b650-80a0-8633-018ee6a70661', N'Jane Doe'),
('fd94223f-4cf2-8d32-8634-018ee6a70661', N'Dan Turéll');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AuthorId', N'Name') AND [object_id] = OBJECT_ID(N'[Authors]'))
    SET IDENTITY_INSERT [Authors] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'ContentTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[ContentTypes]'))
    SET IDENTITY_INSERT [ContentTypes] ON;
INSERT INTO [ContentTypes] ([ContentTypeId], [Name])
VALUES ('3acf1aa9-9c59-88f9-8635-018ee6a70661', N'AudioBook'),
('6784f6c1-53c3-8ccb-8636-018ee6a70661', N'EBook');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'ContentTypeId', N'Name') AND [object_id] = OBJECT_ID(N'[ContentTypes]'))
    SET IDENTITY_INSERT [ContentTypes] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'GenreId', N'Name') AND [object_id] = OBJECT_ID(N'[Genres]'))
    SET IDENTITY_INSERT [Genres] ON;
INSERT INTO [Genres] ([GenreId], [Name])
VALUES ('0e495e0f-3540-80a5-8642-018ee6a70661', N'Thriller'),
('1911490d-6992-884b-863f-018ee6a70661', N'Fantasy'),
('1b5281d7-9a59-86ae-8646-018ee6a70661', N'Non-Fiction'),
('50ce0144-2508-8a0b-863a-018ee6a70661', N'Horror'),
('529f0143-3da5-83be-8649-018ee6a70661', N'Humor'),
('5c82852d-69f6-8c86-863b-018ee6a70661', N'History'),
('5f11dac9-1096-846f-864c-018ee6a70661', N'Short story'),
('603dabab-ddf7-8c54-863d-018ee6a70661', N'Fiction'),
('6a9135be-d397-8a7a-864b-018ee6a70661', N'Adventure'),
('749e96f4-6b3d-88fd-8639-018ee6a70661', N'Romance'),
('7605691d-f950-8810-8640-018ee6a70661', N'Biography'),
('89e42f8e-3e8a-8003-8647-018ee6a70661', N'Self-help'),
('8e774635-8f1b-882b-8645-018ee6a70661', N'Satire'),
('986a330a-e655-8719-8648-018ee6a70661', N'Poetry'),
('a726940e-398d-82cb-863c-018ee6a70661', N'Science-Fiction'),
('a79394b0-5e75-8dea-864a-018ee6a70661', N'Action'),
('c0d0a84f-ac3e-862d-8643-018ee6a70661', N'Young adult'),
('ccb45f43-ab7e-8e3e-8644-018ee6a70661', N'Mystery'),
('d136e723-8382-8021-863e-018ee6a70661', N'Novel'),
('ec723f94-ebc7-8cdb-8641-018ee6a70661', N'True crime');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'GenreId', N'Name') AND [object_id] = OBJECT_ID(N'[Genres]'))
    SET IDENTITY_INSERT [Genres] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccountId', N'AccessFailedCount', N'AccountTypeId', N'ConcurrencyStamp', N'DeletedDate', N'Email', N'EmailConfirmed', N'LastSignIn', N'LockoutEnabled', N'LockoutEnd', N'NormalizedEmail', N'NormalizedUserName', N'PasswordHash', N'PhoneNumber', N'PhoneNumberConfirmed', N'SecurityStamp', N'TwoFactorEnabled', N'UserName') AND [object_id] = OBJECT_ID(N'[Accounts]'))
    SET IDENTITY_INSERT [Accounts] ON;
INSERT INTO [Accounts] ([AccountId], [AccessFailedCount], [AccountTypeId], [ConcurrencyStamp], [DeletedDate], [Email], [EmailConfirmed], [LastSignIn], [LockoutEnabled], [LockoutEnd], [NormalizedEmail], [NormalizedUserName], [PasswordHash], [PhoneNumber], [PhoneNumberConfirmed], [SecurityStamp], [TwoFactorEnabled], [UserName])
VALUES ('3953e976-a0af-81ae-863a-018ee6a70583', 0, 'a321a671-396d-8850-8635-018ee6a70583', N'Publisher2SeedConcurrencyStamp', NULL, N'Publisher2@Test.com', CAST(1 AS bit), '2024-04-16T11:24:49.4113826Z', CAST(1 AS bit), NULL, N'PUBLISHER2@TEST.COM', N'PUBLISHER2@TEST.COM', N'AQAAAAIAAYagAAAAEBZyFaUk1E9BUO9cZwccloPsxq5nQoizg2PH0sZM8M0SxjQaUDg+MLhaJLp6c4+KKQ==', N'4565432109', CAST(0 AS bit), N'Publisher2SeedSecurityStamp', CAST(0 AS bit), N'Publisher2@Test.com'),
('4abd85b6-ace5-8e0c-8639-018ee6a70583', 0, 'a321a671-396d-8850-8635-018ee6a70583', N'PublisherSeedConcurrencyStamp', NULL, N'Publisher@Test.com', CAST(1 AS bit), '2024-04-16T11:24:49.4113811Z', CAST(1 AS bit), NULL, N'PUBLISHER@TEST.COM', N'PUBLISHER@TEST.COM', N'AQAAAAIAAYagAAAAENfIJ9poQz89UGOOtxEPaZd0CstDxMW2wsVMVoUxEFUrU6waMOQ/+SAOc6FUJV5x7A==', N'4576543210', CAST(0 AS bit), N'PublisherSeedSecurityStamp', CAST(0 AS bit), N'Publisher@Test.com'),
('c3eb20d0-0611-8a21-863b-018ee6a70583', 0, '898f9a3a-e0bd-85ab-8636-018ee6a70583', N'OperatorSeedConcurrencyStamp', NULL, N'Operator@Test.com', CAST(1 AS bit), '2024-04-16T11:24:49.4113840Z', CAST(1 AS bit), NULL, N'OPERATOR@TEST.COM', N'OPERATOR@TEST.COM', N'AQAAAAIAAYagAAAAEMqM+XlmsM3mBxFGvoIVezJ7P7XXVJozqgLN9SMOnGCGk6L3PkgFVjNBxAgp+5RLMw==', N'4554321098', CAST(0 AS bit), N'OperatorSeedSecurityStamp', CAST(0 AS bit), N'Operator@Test.com'),
('c93c0065-b9be-8b6d-8638-018ee6a70583', 0, '69d8cb70-da6c-8d69-8634-018ee6a70583', N'UserSeedConcurrencyStamp', NULL, N'User@Test.com', CAST(1 AS bit), '2024-04-16T11:24:49.4113786Z', CAST(1 AS bit), NULL, N'USER@TEST.COM', N'USER@TEST.COM', N'AQAAAAIAAYagAAAAEF4ijOoxqmvHcPSApOJZXPWRRQIaIf2+cOIxfDc8c2jKpDSCbJ5FJ/ffMcwReygRQA==', N'4587654321', CAST(0 AS bit), N'UserSeedSecurityStamp', CAST(0 AS bit), N'User@Test.com');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AccountId', N'AccessFailedCount', N'AccountTypeId', N'ConcurrencyStamp', N'DeletedDate', N'Email', N'EmailConfirmed', N'LastSignIn', N'LockoutEnabled', N'LockoutEnd', N'NormalizedEmail', N'NormalizedUserName', N'PasswordHash', N'PhoneNumber', N'PhoneNumberConfirmed', N'SecurityStamp', N'TwoFactorEnabled', N'UserName') AND [object_id] = OBJECT_ID(N'[Accounts]'))
    SET IDENTITY_INSERT [Accounts] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'OperatorId', N'AccountId', N'Name', N'Surname') AND [object_id] = OBJECT_ID(N'[Operators]'))
    SET IDENTITY_INSERT [Operators] ON;
INSERT INTO [Operators] ([OperatorId], [AccountId], [Name], [Surname])
VALUES ('3208b196-86e2-8bfb-8651-018ee6a70661', 'c3eb20d0-0611-8a21-863b-018ee6a70583', N'Selena', N'Gomez');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'OperatorId', N'AccountId', N'Name', N'Surname') AND [object_id] = OBJECT_ID(N'[Operators]'))
    SET IDENTITY_INSERT [Operators] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'PublisherId', N'AccountId', N'Name') AND [object_id] = OBJECT_ID(N'[Publishers]'))
    SET IDENTITY_INSERT [Publishers] ON;
INSERT INTO [Publishers] ([PublisherId], [AccountId], [Name])
VALUES ('1e472e88-5472-8424-8638-018ee6a70661', '3953e976-a0af-81ae-863a-018ee6a70583', N'Forlaget Als'),
('b6104f24-dc6c-8bf5-8637-018ee6a70661', '4abd85b6-ace5-8e0c-8639-018ee6a70583', N'Gyldendal');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'PublisherId', N'AccountId', N'Name') AND [object_id] = OBJECT_ID(N'[Publishers]'))
    SET IDENTITY_INSERT [Publishers] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'UserId', N'AccountId', N'Birthday', N'Name', N'Surname') AND [object_id] = OBJECT_ID(N'[Users]'))
    SET IDENTITY_INSERT [Users] ON;
INSERT INTO [Users] ([UserId], [AccountId], [Birthday], [Name], [Surname])
VALUES ('858e5f39-fee7-8cfb-8652-018ee6a70661', 'c93c0065-b9be-8b6d-8638-018ee6a70583', '1993-04-12', N'Thomas', N'Berlin');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'UserId', N'AccountId', N'Birthday', N'Name', N'Surname') AND [object_id] = OBJECT_ID(N'[Users]'))
    SET IDENTITY_INSERT [Users] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'BookId', N'BookContentUri', N'ContentTypeId', N'CoverImageUri', N'IsHidden', N'Length', N'PublicationDate', N'PublisherId', N'Summary', N'Title') AND [object_id] = OBJECT_ID(N'[Books]'))
    SET IDENTITY_INSERT [Books] ON;
INSERT INTO [Books] ([BookId], [BookContentUri], [ContentTypeId], [CoverImageUri], [IsHidden], [Length], [PublicationDate], [PublisherId], [Summary], [Title])
VALUES ('75d579a7-217e-8b28-864e-018ee6a70661', N'Domain\Seeding\Files\skyggespil.epub', '6784f6c1-53c3-8ccb-8636-018ee6a70661', N'Domain\Seeding\Files\horse.jpg', CAST(0 AS bit), 123.0E0, '2023-04-07', '1e472e88-5472-8424-8638-018ee6a70661', N'Kentucky, 1850. An enslaved groom named Jarret and a bay foal forge a bond of understanding that will carry the horse to record-setting victories across the South. When the nation erupts in civil war, an itinerant young artist who has made his name on paintings of the racehorse takes up arms for the Union.', N'Horse'),
('7b235615-7afb-8f17-864f-018ee6a70661', N'Domain\Seeding\Files\placeboeffekten.mp3', '3acf1aa9-9c59-88f9-8635-018ee6a70661', N'Domain\Seeding\Files\horse.jpg', CAST(0 AS bit), 123.0E0, '2023-04-07', '1e472e88-5472-8424-8638-018ee6a70661', N'Kentucky, 1850. An enslaved groom named Jarret and a bay foal forge a bond of understanding that will carry the horse to record-setting victories across the South. When the nation erupts in civil war, an itinerant young artist who has made his name on paintings of the racehorse takes up arms for the Union.', N'Horse'),
('81851b1b-bb47-8cb2-864d-018ee6a70661', N'Domain\Seeding\Files\placeboeffekten.mp3', '3acf1aa9-9c59-88f9-8635-018ee6a70661', N'Domain\Seeding\Files\exquisite.jpeg', CAST(0 AS bit), 3600.0E0, '2018-07-01', 'b6104f24-dc6c-8bf5-8637-018ee6a70661', N'The exquisite creations embody our best artistic endeavors, and offer a glimpse of the greatness of the civilizations that produced them. Their sheer beauty and charm are enough for us to marvel at, let alone the large sum of resources, efforts and time poured into making them. In this book, we hope to follow our predecessors'' footprints in the endless pursuit of exquisite beauty, and to explore the possibilities of how this style might blaze new trails in today''s graphic design world.', N'Exquisite'),
('e0ecbef2-ff07-867e-8650-018ee6a70661', N'Domain\Seeding\Files\skyggespil.epub', '6784f6c1-53c3-8ccb-8636-018ee6a70661', N'Domain\Seeding\Files\skyggespil.png', CAST(0 AS bit), 344.0E0, '2021-09-28', 'b6104f24-dc6c-8bf5-8637-018ee6a70661', CONCAT(CAST(N'I 1600-tallets Aalborg straffes trolddom med døden, og før 14-årige Gry ved af det, sender en hekseanklage hende på bålet.' AS nvarchar(max)), nchar(13), nchar(10), N'Men de glubske flammer brænder hende ikke som de burde. ', nchar(13), nchar(10), N'Syttenårige Akela har accepteret dronning Soras tilbud om en plads ved hoffet.', nchar(13), nchar(10), N'Her skal hun gennemføre skyggespillet; en række magiske dueller der afgør de Udvalgtes fremtid.', nchar(13), nchar(10), N'Kun ved at udmærke sig og opnå en plads som dronningens rådgiver kan Akela beskytte sin søster og forhindre at krigen rammer deres by. Desværre er der seks Udvalgte og blot én plads i hofrådet.', nchar(13), nchar(10), N'Mens oprørerne angriber, og bedrageriske skygger dukker op uden for skyggespillet, optrevler Akela den royale slægts hemmeligheder. Men hvem tør hun stole på når alle bekriger hinanden i dronningens spil?'), N'Shadow game');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'BookId', N'BookContentUri', N'ContentTypeId', N'CoverImageUri', N'IsHidden', N'Length', N'PublicationDate', N'PublisherId', N'Summary', N'Title') AND [object_id] = OBJECT_ID(N'[Books]'))
    SET IDENTITY_INSERT [Books] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AuthorId', N'BookId') AND [object_id] = OBJECT_ID(N'[BookAuthors]'))
    SET IDENTITY_INSERT [BookAuthors] ON;
INSERT INTO [BookAuthors] ([AuthorId], [BookId])
VALUES ('c9050d9a-b650-80a0-8633-018ee6a70661', '75d579a7-217e-8b28-864e-018ee6a70661'),
('fd94223f-4cf2-8d32-8634-018ee6a70661', '75d579a7-217e-8b28-864e-018ee6a70661'),
('c9050d9a-b650-80a0-8633-018ee6a70661', '7b235615-7afb-8f17-864f-018ee6a70661'),
('fd94223f-4cf2-8d32-8634-018ee6a70661', '7b235615-7afb-8f17-864f-018ee6a70661'),
('967d8335-aca6-8ed7-8632-018ee6a70661', '81851b1b-bb47-8cb2-864d-018ee6a70661');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'AuthorId', N'BookId') AND [object_id] = OBJECT_ID(N'[BookAuthors]'))
    SET IDENTITY_INSERT [BookAuthors] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'BookId', N'GenreId') AND [object_id] = OBJECT_ID(N'[BookGenres]'))
    SET IDENTITY_INSERT [BookGenres] ON;
INSERT INTO [BookGenres] ([BookId], [GenreId])
VALUES ('75d579a7-217e-8b28-864e-018ee6a70661', '50ce0144-2508-8a0b-863a-018ee6a70661'),
('75d579a7-217e-8b28-864e-018ee6a70661', '603dabab-ddf7-8c54-863d-018ee6a70661'),
('75d579a7-217e-8b28-864e-018ee6a70661', '7605691d-f950-8810-8640-018ee6a70661'),
('75d579a7-217e-8b28-864e-018ee6a70661', 'd136e723-8382-8021-863e-018ee6a70661'),
('7b235615-7afb-8f17-864f-018ee6a70661', '50ce0144-2508-8a0b-863a-018ee6a70661'),
('7b235615-7afb-8f17-864f-018ee6a70661', '603dabab-ddf7-8c54-863d-018ee6a70661'),
('7b235615-7afb-8f17-864f-018ee6a70661', '7605691d-f950-8810-8640-018ee6a70661'),
('7b235615-7afb-8f17-864f-018ee6a70661', 'd136e723-8382-8021-863e-018ee6a70661'),
('81851b1b-bb47-8cb2-864d-018ee6a70661', '5c82852d-69f6-8c86-863b-018ee6a70661'),
('81851b1b-bb47-8cb2-864d-018ee6a70661', '749e96f4-6b3d-88fd-8639-018ee6a70661'),
('81851b1b-bb47-8cb2-864d-018ee6a70661', 'ec723f94-ebc7-8cdb-8641-018ee6a70661');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'BookId', N'GenreId') AND [object_id] = OBJECT_ID(N'[BookGenres]'))
    SET IDENTITY_INSERT [BookGenres] OFF;
GO

IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'UserBookId', N'AccessTypeId', N'AcquireDate', N'BookId', N'ProgressInProcent', N'UserId') AND [object_id] = OBJECT_ID(N'[UserBooks]'))
    SET IDENTITY_INSERT [UserBooks] ON;
INSERT INTO [UserBooks] ([UserBookId], [AccessTypeId], [AcquireDate], [BookId], [ProgressInProcent], [UserId])
VALUES ('0aaea5fa-5533-8d4b-8654-018ee6a70661', 'ed9e0588-ec9d-8128-8630-018ee6a70583', '2024-04-16T11:24:49.6335200Z', '75d579a7-217e-8b28-864e-018ee6a70661', CAST(0 AS real), '858e5f39-fee7-8cfb-8652-018ee6a70661'),
('86228abd-f2ac-8c3a-8653-018ee6a70661', 'ed9e0588-ec9d-8128-8630-018ee6a70583', '2024-04-16T11:24:49.6335180Z', '81851b1b-bb47-8cb2-864d-018ee6a70661', CAST(45.34 AS real), '858e5f39-fee7-8cfb-8652-018ee6a70661');
IF EXISTS (SELECT * FROM [sys].[identity_columns] WHERE [name] IN (N'UserBookId', N'AccessTypeId', N'AcquireDate', N'BookId', N'ProgressInProcent', N'UserId') AND [object_id] = OBJECT_ID(N'[UserBooks]'))
    SET IDENTITY_INSERT [UserBooks] OFF;
GO

INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
VALUES (N'20240416112450_Seeding', N'8.0.3');
GO

COMMIT;
GO
```