## Remove header

```yaml
no-header:
  card-mod-theme: no-header

  card-mod-root: |
    app-toolbar {
      display: none;
    }
```

With only one view
![image](https://user-images.githubusercontent.com/1299821/95455298-f0256580-096d-11eb-9866-2f8f4ba42d9c.png)

With multiple views
![image](https://user-images.githubusercontent.com/1299821/95455284-e865c100-096d-11eb-91c6-d048664e4514.png)


## Display battery level in background of entities with `battery` or `battery_level` attributes
```yaml
battery-rows:
  card-mod-theme: battery-rows

  card-mod-row: |
    :host {
      display: block;
      {% set battery = state_attr(config.entity, 'battery') or state_attr(config.entity, 'battery_level') %}
      {% if battery %}
        background: linear-gradient(to right, rgba(0,255,0,0.5), {{battery}}%, white {{battery}}%);
      {% endif %}
    }
```

![image](https://user-images.githubusercontent.com/1299821/95456406-902fbe80-096f-11eb-91ee-aa222171b8b3.png)

## Put a custom secodary-info text in entities that have a battery
```
custom-secondary:
  card-mod-theme: custom-secondary
  card-mod-row-yaml: |
    hui-generic-entity-row$: |
      {% set battery = state_attr(config.entity, 'battery') or state_attr(config.entity, 'battery_level') %}
      {% if battery %}
        .info.text-content::after {
          content: "{{battery}}%";
          display: block;
            color: var(--secondary-text-color);
        }
      {% endif %}
```
![image](https://user-images.githubusercontent.com/1299821/95458066-ff0e1700-0971-11eb-850a-c3a0505177f5.png)

`.info.text-content` will select only rows that don't already have a secondary-info row.