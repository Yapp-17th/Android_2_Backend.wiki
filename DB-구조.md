## init

* address
```sql
insert into address(id, city, created_at, updated_at) values(1, 'JONGNO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(2, 'JUNG_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(3, 'YONGSAN_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(4, 'SEONGDONG_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(5, 'GWANGJIN_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(6, 'DONGDAEMUN_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(7, 'JUNGNANG_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(8, 'SEONGBUK_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(9, 'GANGBUK_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(10, 'DOBONG_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(11, 'NOWON_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(12, 'EUNPYEONG_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(13, 'SEODAEMUN_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(14, 'MAPO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(15, 'YANGCHEON_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(16, 'GANGSEO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(17, 'GURO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(18, 'GEUMCHEON_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(19, 'YEONGDEUNGPO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(20, 'DONGJAK_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(21, 'GWANAK_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(22, 'SEOCHO_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(23, 'GANGNAM_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(24, 'SONGPA_GU', now(), null);
insert into address(id, city, created_at, updated_at) values(25, 'GANGDONG_GU', now(), null);
```

* category
```sql
insert into category(id, exercise, created_at, updated_at) values(1, 'SOCCER', now(), null);
insert into category(id, exercise, created_at, updated_at) values(2, 'BASKETBALL', now(), null);
insert into category(id, exercise, created_at, updated_at) values(3, 'TENNIS', now(), null);
insert into category(id, exercise, created_at, updated_at) values(4, 'RUNNING', now(), null);
insert into category(id, exercise, created_at, updated_at) values(5, 'HIKING', now(), null);
insert into category(id, exercise, created_at, updated_at) values(6, 'BICYCLE', now(), null);
insert into category(id, exercise, created_at, updated_at) values(7, 'CLIMBING', now(), null);
insert into category(id, exercise, created_at, updated_at) values(8, 'VOLLYBALL', now(), null);
insert into category(id, exercise, created_at, updated_at) values(9, 'BASEBALL', now(), null);
insert into category(id, exercise, created_at, updated_at) values(10, 'FUTSAL', now(), null);
insert into category(id, exercise, created_at, updated_at) values(11, 'BADMINTON', now(), null);
insert into category(id, exercise, created_at, updated_at) values(12, 'RUGBY', now(), null);
insert into category(id, exercise, created_at, updated_at) values(13, 'BOXING', now(), null);
insert into category(id, exercise, created_at, updated_at) values(14, 'ICE_HOKEY', now(), null);
insert into category(id, exercise, created_at, updated_at) values(15, 'GOLF', now(), null);
insert into category(id, exercise, created_at, updated_at) values(16, 'OTHERS', now(), null);
```
* tag
```sql
insert into tag(id, name, created_at, updated_at) values(1, 'TIGHT_USER', now(), null);
insert into tag(id, name, created_at, updated_at) values(2, 'FUN_USER', now(), null);
```

## 테스트용 데이터

* user
```sql
insert into user(id, access_token, username, nickname, email, intro, status, created_at, updated_at) values(1, "accessToken1", "박소연", "소연", "soyeon@gmail.com", "안녕하세요", now(), now());

```