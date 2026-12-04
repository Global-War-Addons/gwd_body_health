Русский: [README.md](README.md)

# gwd_body_health — "Body Health"

A GlobalWar addon: health by body parts (head, torso, left/right arm, left/right leg). Lua scripts, configs, strings and
options; the files of the base are neither replaced nor edited, the engine is not edited. It depends on no other addon.

## How it plays

- Every part has health 0..100. Damage goes to the part by the bone of the hit (a bone that is not in the list is the
  torso) and equals the health really lost (the armor and the helmet are counted). Gunfire, strike, wound and explosion
  count; radiation, psy, chemical, burns and unknown hit types do not hurt the parts (`[hit_scale]` in
  `gwd_body_health.ltx`). The bone table is rebuilt when the actor model (outfit) changes.
- A part **never kills by itself**. Below the threshold (option, 50%) it gives a penalty that grows toward zero:
  - legs: lower `set_actor_run_coef` / `set_actor_sprint_koef` / `set_actor_jump_speed`; a leg that is out - no jump;
  - torso: smaller `set_actor_max_walk_weight` (up to -15 kg by default);
  - arms: `scope_shake.anm` now and then while aiming;
  - head: `snd_shock.ppe` now and then, `shell_shock.anm` as well for a bad injury.
- Treatment: `bandage`, `bio_bandage` - the most hurt part, `medkit*` - all parts (`gwd_body_health_items.ltx`).
  Natural recovery follows the game time and pauses while bleeding (`db.actor.bleeding`).
- The indicator is an `addons.register_hud_widget` widget: six blocks of the white texture of the base
  (`ui\gw_music_white`) painted green/yellow/red/dark red. A silhouette comes later (needs art).
- The mode "death by head or torso" is the option `lethal_head_torso`, off by default.

## Actor parameters: additions only

Speed, jump and weight are changed by **deltas** from the current value: the addon remembers its addition and takes back
exactly it (`on_unload`, death, the option turned off). The engine re-reads the base values when the actor spawns, so the
addition is not saved and is applied again on `actor_on_first_update` (and in the tick). The values of other systems (for
example `gwd_skills`) are not overwritten.

`set_additional_max_walk_weight` is a method of an outfit/backpack object, not of the actor, so the weight is changed with
`set_actor_max_walk_weight` (`m_MaxWalkWeight` of the actor condition).

## Settings (the tab "Body health", `axr_options.ltx [gwd_body_health]`)

`enable`, `hud_mode` (always/hurt/off, `hurt`), `limp_threshold` (10-90, 50), `limp_strength_pct` (0-200, 100),
`tremor_enable`, `tremor_strength_pct` (25-300, 100), `head_effect`, `torso_weight_penalty`, `regen_enable`,
`regen_per_hour` (0-120, 30), `damage_scale_pct` (10-300, 100), `lethal_head_torso` (off). The id of an option in the ltx
is `gwd_body_health_<name>`.

## Save

`addons.state("gwd_body_health")`: `parts = {head, torso, l_arm, r_arm, l_leg, r_leg}` (numbers 0..100), `regen_t` - the
time of the last recovery step (`utils.CTime_to_table`). Format version 1.

## Console

`gwd_body_health_hurt <part> <points>` - hurt a part (head, torso, l_arm, r_arm, l_leg, r_leg); `gwd_body_health_reset` -
restore all health.

## Known limits

- Changing the weapon is not slowed down (no access to its speed from Lua).
- The shaking is a camera effect, not a real weapon spread (no spread export in Lua).
- `actor_on_hit_callback` gives the power of the hit BEFORE the armor, so the points of a part are counted from the health the actor has really lost by the next frame (`loss 0..1 * hit_to_points * hit_scale * dmg_mult`, `hit_to_points = 120` by default: losing 0.3 to a leg is about 36 points). If the armor or the helmet took it all, the part is not hurt. A hit type with no entry in `[hit_scale]` counts as 0.
- For aiming the zoom is bound to the id of the active weapon (no zoom state export in Lua): changing the weapon drops the shaking.
- No ear ringing: a post-effect only.

## Files

- `addon.ltx`, `catalog/` - manifest and catalog card; `.github/` - catalog checks.
- `gamedata/scripts/gwd_body_health_main.script` - entry, options, subscriptions, commands; `_common` - constants and
  options; `_parts` - parts, bones, damage, treatment, recovery; `_fx` - penalties; `_hud` - widget.
- `gamedata/configs/gwd_body_health.ltx` - bones, hit types, multipliers; `gwd_body_health_items.ltx` - treatment;
  `configs/ui/gwd_body_health(_16).xml` - widget; `configs/text/{rus,eng}/st_gwd_body_health.xml` - strings.