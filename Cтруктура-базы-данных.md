```BEGIN TRANSACTION;
CREATE TABLE IF NOT EXISTS "commands" (
	"id"	INTEGER NOT NULL UNIQUE,
	"idx"	INTEGER NOT NULL,
	"type_id"	INTEGER NOT NULL,
	"chnl_id"	INTEGER NOT NULL,
	"wcc_oa_tag"	TEXT NOT NULL, 
	"KKS"	TEXT,
	"comment"	TEXT,
	PRIMARY KEY("id" AUTOINCREMENT)
);
CREATE TABLE IF NOT EXISTS "messages_analog" ( --таблица сигналов передающихся из системы СКУ ЭЧ аналогового типа
	"id"	INTEGER NOT NULL,
	"idx"	NUMERIC NOT NULL UNIQUE,
	"wcc_oa_tag"	TEXT NOT NULL,
	"kks"	TEXT,
	"fzp"	INTEGER DEFAULT 0,
	"comment"	TEXT,
	PRIMARY KEY("id" AUTOINCREMENT)
);
CREATE TABLE IF NOT EXISTS "messages_binary" ( --таблица сигналов передающихся из системы СКУ ЭЧ бинарного типа
	"id"	INTEGER NOT NULL,
	"idx"	INTEGER NOT NULL UNIQUE,
	"wcc_oa_tag"	TEXT NOT NULL,
	"kks"	TEXT,
	"fzp"	INTEGER DEFAULT 0,
	"comment"	TEXT,
	PRIMARY KEY("id" AUTOINCREMENT)
);
CREATE TABLE IF NOT EXISTS "messages_integer" ( --таблица сигналов передающихся из системы СКУ ЭЧ цифрового типа
	"id"	INTEGER NOT NULL,
	"idx"	INTEGER NOT NULL UNIQUE,
	"wcc_oa_tag"	TEXT NOT NULL,
	"kks"	TEXT,
	"fzp"	INTEGER DEFAULT 0,
	"comment"	TEXT,
	PRIMARY KEY("id" AUTOINCREMENT)
);
COMMIT;
```