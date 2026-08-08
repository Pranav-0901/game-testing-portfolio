# Game Testing Checklist

## 1. Installation & Launch
- [ ] Game installs successfully
- [ ] Game launches without crash
- [ ] First-time setup works
- [ ] Required permissions behave correctly
- [ ] Game exits cleanly

## 2. Gameplay
- [ ] Player movement works
- [ ] Jump/crouch/sprint mechanics work
- [ ] Combat actions work
- [ ] Weapons/items can be equipped
- [ ] Damage is calculated correctly
- [ ] Health/death/revival works
- [ ] Mission objectives update correctly
- [ ] Rewards/progression are granted correctly

## 3. Collision & Physics
- [ ] Player cannot pass through intended solid objects
- [ ] Player does not become stuck in geometry
- [ ] Vehicles interact correctly with terrain
- [ ] Objects do not float unexpectedly
- [ ] Physics behaves correctly after reload

## 4. UI/UX
- [ ] HUD displays correct information
- [ ] Menus open and close correctly
- [ ] Buttons respond correctly
- [ ] Text is readable
- [ ] Controller/keyboard navigation works
- [ ] Notifications appear correctly
- [ ] No overlapping UI elements

## 5. Save/Load
- [ ] Manual save works
- [ ] Auto-save works
- [ ] Save file loads correctly
- [ ] Progress is preserved
- [ ] Items/progression remain after reload
- [ ] Corrupted/missing save is handled gracefully

## 6. Audio
- [ ] Music plays correctly
- [ ] SFX trigger correctly
- [ ] Dialogue plays correctly
- [ ] Volume settings work
- [ ] Audio does not loop unexpectedly
- [ ] Audio is synchronized with events

## 7. Performance
- [ ] Stable frame rate during normal gameplay
- [ ] No severe frame drops in busy areas
- [ ] No memory-related crashes during extended play
- [ ] Loading times are reasonable
- [ ] Texture/asset streaming behaves correctly
- [ ] Performance is checked at supported settings

## 8. Compatibility
- [ ] Supported resolutions work
- [ ] Fullscreen/windowed modes work
- [ ] Keyboard and mouse work
- [ ] Supported controllers work
- [ ] Supported GPU configurations work
- [ ] Graphics settings apply correctly

## 9. Multiplayer (if applicable)
- [ ] Matchmaking works
- [ ] Joining/leaving sessions works
- [ ] Player state synchronizes
- [ ] Network disconnect is handled
- [ ] Reconnection behaves correctly
- [ ] No unintended duplication/exploit behavior

## 10. Regression
- [ ] Fixed defects retested
- [ ] Related features retested
- [ ] Critical gameplay paths rechecked
- [ ] Save/load retested after major changes
- [ ] Performance rechecked after large changes
