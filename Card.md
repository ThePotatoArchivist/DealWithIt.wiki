To create a card, create a JSON file at `data/<namespace>/dealwithit/card/<path>.json`.

For example, this will create a card `example:red_card`

`data/example/dealwithit/card/red_card.json`

```jsonc
{
  // The tooltip that appears on the card item
  "description": {
    "translate": "card.example.red_card"
  }
}
```

The card will expect a texture `<namespace>:dealwithit/card/<path>`. You can supply this by creating a file at `assets/<namespace>/textures/dealwithit/card/<path>.png`, but if you have many similar cards you may want to use a [[Cartesian Composite]] sprite source instead.