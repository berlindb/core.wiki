# Managing Tables and Upgrades

`Table` owns the physical database table.

It knows the table name, version, schema, multisite behavior, and upgrade callbacks.

## Basic Table Class

```php
class WidgetsTable extends Table {
	protected $name           = 'widgets';
	protected $description    = 'Acme widgets';
	protected $prefix         = 'acme';
	protected $version        = '1.0.0';
	protected $db_version_key = 'acme_widgets_db_version';
	protected $schema         = WidgetSchema::class;
}
```

## Installing and Upgrading

```php
$table = new WidgetsTable();
$table->maybe_upgrade();
```

`maybe_upgrade()` checks the stored database version and runs installation or pending upgrades when needed.

Useful methods:

- `install()`
- `uninstall()`
- `maybe_upgrade()`
- `needs_upgrade()`
- `get_version()`
- `get_pending_upgrades()`
- `upgrade_to()`

## Upgrade Callbacks

Register upgrade callbacks with version keys:

```php
class WidgetsTable extends Table {
	protected $version = '1.1.0';

	protected $upgrades = array(
		'1.1.0' => 'upgrade_to_110',
	);

	protected function upgrade_to_110() {
		$this->add_index(
			array(
				'name'    => 'status',
				'columns' => array( 'status' ),
			)
		);
	}
}
```

Keep upgrade methods idempotent. A table may be installed fresh, partially upgraded, or checked repeatedly during development.

## Table Maintenance

`Table` exposes helpers for common MySQL table operations:

- `exists()`
- `status()`
- `columns()`
- `indexes()`
- `column_exists()`
- `index_exists()`
- `create()`
- `drop()`
- `truncate()`
- `delete_all()`
- `duplicate()`
- `copy()`
- `rename()`
- `count()`
- `analyze()`
- `check()`
- `checksum()`
- `optimize()`
- `repair()`

## Multisite

Tables can be site-specific or global:

```php
protected $global = true;
```

Site-specific tables follow the current blog prefix. Global tables use the network/global database prefix behavior provided by the connection adapter.

## Table Names

There are three prefixes to keep straight:

- WordPress database prefix, such as `wp_`.
- BerlinDB table prefix from `Table::$prefix`, such as `acme`.
- Table name from `Table::$name`, such as `widgets`.

Together, these usually produce `wp_acme_widgets`.
