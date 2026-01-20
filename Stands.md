# API Documentation: Stands
Stands are a custom [Consumable Type](https://github.com/Steamodded/smods/wiki/SMODS.ObjectType). Arrow offers the basic framework for Stands as they appear in the following mods:
- [Cardsauce](https://github.com/BarrierTrio/Cardsauce)
- [JoJo's Balatro Adventure](https://github.com/VivianGiacobbi/jojobal)
- [JoJo's Balatro Fanworks](https://github.com/VivianGiacobbi/fanworks-balatro)

<img width="1551" height="809" alt="{064AB9B0-28D5-4EA1-9880-3099F659AE8A}" src="https://github.com/user-attachments/assets/50f0d589-a7c8-4621-aece-9486c25e5033" />

## Item Declaration
Stands are declared using `SMODS.Consumable`
* **Required Arguments**
  * `set = 'Stand'`
  * `rarity = 'StandRarity'`: The 'StandRarity' and 'EvolvedRarity' types are used for separate custom pools.
  * `soul_pos`: Stands almost universally use soul sprites
* **Config Parameters**
Place the following parameters in the config table.
  * `aura_colors`: A list of two hexadecimal strings or SMODS.Gradient keys
  * `stand_mask`: Set to true if you want your Stand to use a custom mask shader, see below in Atlas Format
  * `evolve_key`: A key of a card this stand will evolve into when called with `SMODS.stands.evolve_stand()`.
    * A Stand is not required to use `EvolvedRarity` as its rarity to be specified as an evolved key. Cards can also "devolve" if desired.

## Atlas Format
Stands should be formatted in horizontal atlases with at least two "units" of 71x95. A third unit can also be used if `stand_mask` is set to true.

<img width="1365" height="626" alt="{241CE08A-D291-46B9-9F9B-624369023615}" src="https://github.com/user-attachments/assets/15c5395d-8c73-4b38-bd83-eec3d00e9a3d" />

* The RED unit (left) is the base card sprite
* The GREEN unit (center) is the stand sprite. This references both the base card sprite 1 unit to the left and the mask sprite 1 unit to the right
* The BLUE unit (right) is the mask. Masks use pure black and pure white to mask out the Stand sprite within the card border despite floating overtop. This can be used for depth effects and other fun tricks. If `stand_mask` isn't true, the third unit will be ignored and the Stand will be drawn with the standard `dissolve` shader like a normal floating sprite

## Global Values
- `G.GAME.stand_rate = 0`: Rate of Stands appearing in the shop
- `G.GAME.evolvedrarity_mod = 0`: Rate of Evolved Stands appearing in the shop
- `G.GAME.modifiers.max_stands = 1`: By default, you can only have one Stand at a time unless modified by items, challenges, etc.
- `G.GAME.modifiers.unlimited_stands`: Bypasses `max_stands` when set to `true`
- `G.GAME.stand_hue_mod`: A global hue value (0 to 360) to shift Stand aura colors using `ArrowAPI.stands.shift_aura_colors`

## Stand Helper Functions
* `ArrowAPI.stands.get_leftmost_stand() -> Card | nil`
  * **@return** The card object of the leftmost Stand in your consumables (regardless of its index in `G.consumeables.cards`).
* `ArrowAPI.stands.get_num_stands() -> number`
  * **@return** The number of stands currently in G.consumeables.cards. Does not count Stands in other Cardareas.
* `ArrowAPi.stands.evolve_stand(stand, loc_message)`
  * Evolves a Stand based on the evolution specified by `center.config.evolve_key`. If that key is not valid, returns early.
  * **@param** `stand: Card`: Card object to evolve
  * **@param** `loc_message: string`: localization key for the message upon evolution. Defaults to `k_stand_evolved`
* `ArrowAPI.stands.new_stand(evolved) -> Card`
  * Creates a random stand in `G.consumeables.cards`
  * **@param** `evolved: boolean`: Whether to draw from the Evolved Stand pool
  * **@return**` The newly created stand object
* `ArrowAPI.stands.flare_aura(stand, delay_time)`
  * Queues an event to animate the Stand's aura using a custom shader.
  * **@param** `stand: Card`: Stand object to flare, will use the Stand's `aura_colors`
  * **@param** `delay_time: number`: The length of the flare in seconds. This includes both the rise and fall of the animation
  * When using with return tables, follow the given format to ensure the aura flares before other return messages:
  ```
  return {
    func = function()
      ArrowAPI.stands.flare_aura(card, 0.50)
    end,
    extra = {
      card = card,
    }
  }
  ```
  * Additionally, when applying repetitions, you can use the custom key `pre_func` to ensure the aura flares before other keys messages are queued:
  ```
  return {
    pre_func = function()
      ArrowAPI.stands.flare_aura(card, 0.5)
    end,
    message = localize('k_again_ex'),
    repetitions = card.ability.extra.repetitions,
    card = card
  }
  ```
* `ArrowAPI.stands.shift_aura_colors(stand)`
  * Performs a chroma shift of the Stand center's default aura colors based on the value of `G.GAME.stand_hue_mod` and applies it to the card instance
  * **@param** `stand: Card`: Stand object to shift the colors of
* `ArrowAPI.stands.set_stand_sprites(stand)
  * Sets up a Stand's aura sprites.
  * This is automatically called when a center is applied to a card instance in `Card:set_ability`
* `ArrowAPI.stands.get_win_sticker(center, index) -> string | number`
  * Equivalent function to vanilla's `get_joker_win_sticker()` for Stands
  * **@param** `center: SMODS.Center`: Center object to retrieve win sticker for
  * **@param** `index: boolean`: Specifies whether this function returns the index (when true) or sticker key (when false). Defaults to false.
* `ArrowAPI.stands.set_stand_win()`
  * Equivalent function to vanilla's `set_joker_win()`. Sets the win sticker for all Stands currently in the player's slots.
  * This is automatically called from vanilla's `win_game()` function