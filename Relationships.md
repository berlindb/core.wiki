# Relationships

BerlinDB models relationships between tables, resolves and filters by them, and can optionally
emit real `FOREIGN KEY` DDL. Relationships are **unenforced by default** — integrity lives at the
application layer, matching WordPress's avoidance of real foreign keys — but the shape is
`FOREIGN KEY`-compatible, so it can emit DDL and be introspected back.

## Declaring

A relationship has a `type`, a remote `query` class, and a pair of key columns (a `local` side on
this table, a `remote`/`references` side on the other):

- **`belongs_to`** — this row *holds the pointer* at one remote row (the owning / "many" side).
- **`has_many`** — this row *is pointed at* by many remote rows (the parent / "one" side).

**Single-column** relationships use the per-column `relationships` shorthand (the local column is
the declaring column; `column` is the remote key):

```php
// On 'order_id': this row belongs_to one Order.
'relationships' => array(
	array(
		'query'  => \Acme\Database\Queries\Order::class,
		'column' => 'id',
		'type'   => 'belongs_to',
		'name'   => 'order',   // optional accessor name
	),
),
```

**Composite (multi-column)** relationships key on more than one column. The per-column shorthand
is single-column only, so declare them on the **Schema** via `get_relationships()` with
equal-length `columns` (local) and `references` (remote) arrays — the `i`th local column pairs
with the `i`th remote column:

```php
public function get_relationships() {
	return array(
		new \BerlinDB\Database\Kern\Relationship( array(
			'name'       => 'tenant',
			'query'      => \Acme\Database\Queries\Tenant::class,
			'type'       => 'belongs_to',
			'columns'    => array( 'region_id', 'account_id' ),  // local
			'references' => array( 'region_id', 'account_id' ),  // remote
		) ),
	);
}
```

## Fetching — `get_related()`

`get_related( $item, $accessor )` (on the **Query**, not the Row) resolves a relationship for one
shaped item:

```php
$order  = $orders->get_item( 42 );
$tenant = $orders->get_related( $order, 'tenant' );   // belongs_to -> Row or null
$lines  = $orders->get_related( $order, 'items' );    // has_many   -> array of Rows
```

`belongs_to` returns a `Row` or `null`; `has_many` returns an array of `Row`s — the **full** child
set (pagination is a direct `query()`, not an accessor). A composite key must have **all** parts
present, or it resolves to no relation.

## Priming — the `with` query var

Resolving a relationship per item is an N+1 problem. Pass `with` to a `query()` to **batch-warm**
the named accessors' caches in one bulk read, so the later `get_related()` calls fire **zero
SQL**:

```php
$orders = $q->query(
	array(
		'status' => 'complete',
		'with'   => array( 'tenant', 'items' ),
	)
);

foreach ( $orders as $order ) {
	$tenant = $q->get_related( $order, 'tenant' );   // cache hit, no query
}
```

`with` is quiet by default (it only primes the accessor names you list) and works for **both
single-column and composite** relationships. Composite keys use one portable
`( a = ? AND b = ? ) OR ( ... )` read rather than a row-value `IN`, so there is no MySQL version
floor. Empty tuples are cached too, so a no-match / childless lookup is a hit as well. A
single-column `belongs_to` that references a **non-primary** column is primed the same way.

Priming seeds the ordinary result cache, so the standard `last_changed` invalidation applies — a
later `add_item()` / `update_item()` / `delete_item()` on the related table is reflected
automatically.

## Filtering — the `relation` query var

Filter this query's rows by a declared relationship with the `relation` query var, in two
strategies:

- **`'in'`** (default for a single-column `belongs_to`) — materializes the remote subquery into a
  `{fk}__in` filter. Single-column only, and the local foreign-key column must declare
  `'in' => true`.
- **`'join'`** — a real `INNER JOIN` (default) or correlated `EXISTS`. Supports `'join' => 'left'`,
  `'exists' => false` (anti-join / `NOT EXISTS`), operator conditions, and nested `AND`/`OR`
  `where` groups.

```php
// Orders that have a completed line item.
$q->query(
	array(
		'relation' => array(
			'name'     => 'items',
			'where'    => array( 'status' => 'complete' ),
			'strategy' => 'join',
		),
	)
);
```

**Composite keys default to `'join'`** (the `in` materialize strategy is single-column only). The
`ON` clause and the `EXISTS` correlation match on **every** key column, `AND`-ed together:
`ON ( a.fk1 = b.ref1 AND a.fk2 = b.ref2 )`. A malformed or unresolvable `relation` clause **fails
closed** (matches no rows, never all).

## Enforced foreign keys (opt-in DDL)

By default a relationship emits **no** DDL. Set `enforce => true` on a `belongs_to` to emit a real
`FOREIGN KEY` constraint, with optional `on_delete` / `on_update` / `constraint` name. Composite
relationships emit a multi-column key: `FOREIGN KEY ( a, b ) REFERENCES remote ( x, y )`.

Emission is **deferred** by default — a `FOREIGN KEY` inside `CREATE TABLE` would reference a
table that may not exist yet:

- **Deferred** (default): install all tables, then call `$table->add_foreign_keys()` once every
  referenced table exists.
- **Inline**: set the referencing table's `$foreign_keys = 'inline'` when you control install
  order.

Only enable enforcement if you control the storage engine — real foreign keys need InnoDB (MyISAM
silently ignores them).

### Enforcement and caching

Relationship **resolution, filtering, and priming are application-level** and behave identically
whether enforcement is on or off — they read the key columns and query the remote table, never a
real `FOREIGN KEY`. Enforcement only adds DB-level integrity, plus an index on the referenced
columns (a FK requires one), which makes the priming bulk read index-backed.

> **Caveat:** an enforced FK with `ON DELETE` / `ON UPDATE CASCADE` performs DB-level writes that
> **bypass BerlinDB's cache**. BerlinDB rotates `last_changed` only on its own writes, so a cascade
> triggered by MySQL does not invalidate the cascaded table's caches — they can be stale until the
> next BerlinDB write there or a cache flush. Prefer application-level deletes, or flush after a
> cascade-triggering delete. See [Troubleshooting](Troubleshooting).

## Limitations

- **`in` strategy** is single-column only; composite relationships use `join`.
- **Two-hop / many-to-many** via a pivot table is not yet modeled (a relationship `where` names
  remote *columns*, not nested *relationships*).
