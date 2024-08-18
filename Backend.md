```sql
-- Users
create table if not exists users(
    id text primary key unique,
    displayname text not null
);

create table if not exists groups(
    id bigserial unique,
    name text not null unique
);

create table if not exists permissions(
    id bigserial unique,
    name text not null unique
);

create table if not exists users_groups(
    user_id text references users(id),
    group_id bigint references groups(id),
    primary key (user_id, group_id)
);

create table if not exists groups_permissions(
    group_id bigint references groups(id),
    permission_id bigint references permissions(id),
    primary key (group_id, permission_id)
);

-- Restaurant data
create table if not exists restaurants(
    id bigserial unique,
    name text not null,
    address text
);

create table if not exists tags(
    id bigserial unique,
    name text not null unique
);

create table if not exists tagmap(
    restaurant_id bigint references restaurants(id),
    tag_id bigint references tags(id),
    primary key (restaurant_id, tag_id)
);

create table if not exists reviews(
    user_id text references users(id),
    restaurant_id bigint references restaurants(id),
    primary key (user_id, restaurant_id),
    rating integer not null,
    comment text
)
```