# 0.9.x []

# 0.9.45 [01-02-2018]

- Fixed - Copy/Paste and Undo/Redo of notes that contain accent and slide flags.
- Fixed - VU not enabled in Arranger and some other situations.
- Added - Pattern - Link toggle to play patterns linked with pattern change.
- Fixed - Arranger - Clip loop lines.
- Fixed - Arranger - pattern mode, do not show playhead.
- Fixed - Load/New/Create actions stop sequencer.
- Fixed - Crash when removing a BeatBox machine.
- Fixed - Crash resorting PianoRoll children.
- Fixed - MachineMixerInfos validate UI when machine is removed and all machines removed.
- Fixed - MachineMixerInfo - sync ui sliders.

# 0.9.44 [12-29-2017]

- Fixed - Various other little bugs.
- Fixed - Load machine from Preset was broken with Modular and did not create sub components.
- Removed - "Load Sound" as settings are not available for straight off export to a Sound folder like Guide does.
- Fixed - Crash on Play sample in multi sample Beatbox load.

# 0.9.43 [12-28-2017]

- Fixed - AuditionModel for preview/load of multiple beatbox samples.
- Fixed - MachineMixer - controls need to be updated for volume and pan changes.
- Fixed - RemoteControl - controls need to be updated for volume and pan changes.
- Added - Arranger - Clear all section markers action.
- Added - Machine - Setting General > UI > Visible Machines for visible number of machines
- Fixed - Machine - Mute/Solo info is not connected to mixer .
- Fixed - Machine - Allow mute/solo bar to scroll machines.
- Fixed - Machine mute/solo - buttons/background should be disabled when a machine is not active.
- Fixed - RewindControl visible on song mode only.
- Fixed - New Project - press play crash.
- Added - New Project From Template allows inclusion/exclusion of pattern and track data as checkboxes in dialog.


# 0.9.42 [12-27-2017]

- Note - Expect anything in these couple next releases, lots changed.
- Fixed - SubSynth automate LFO2 Rate.
- Fixed - Bassline automate pulse width.
- Fixed - 8BitSynth automate controls.
- Fixed - Organ automate controls (drawbars still need automation).
- Added - Arranger clip Copy, Paste, Cut and Clear operations.
- Added - Arranger Move/Duplicate clip mode.
- Fixed - Pattern selection enable for controls, lasso selection.
- Added - Arranger is follow toggle button.
- Fixed - Load Template, scale set to Chromatic, key C.
- Fixed - Arranger - Track scale is based on tracks in view.
- Fixed - Create machine from Preset audition.
- Fixed - Measure DND bug, last note not copied or duplicated.
- Fixed - Scroll memory in patterns.
- Fixed - DND y offset no lined up when scrolling to drop.
- Fixed - Note/Clips now size only within 30 pixels of start or end, the rest of the clip moves.
- Fixed - Arranger needs to honor snap down to a beat.
- Added - Clear undo buffer, remove Selected clips are in clip operations popup.
- Fixed - Closing right drawer does not close keyboard.
- Fixed - Import Sound does not honor note mutes.
- Fixed - Arranger - Multi Select non functional.

# 0.9.41 [12-17-2017]

- Fixed - (Regression) Scale & Key Change.
- Fixed - (Regression) Position selector.
- Fixed - (Regression) Template load crash.

# 0.9.40 [12-17-2017]

- Refactored - Large part of clip/pattern framwork.
- Added - Accent/Slide to note edits.
- Added - Arranger UI to replace song matrix grid.
- Fixed - PatternPropertiesDialog crash.
- Added - Blue indicator on pattern button to show the pattern exists in a song arranger.
- Added - Help UI for application controls in the main menu.

# 0.9.30 [12-01-2017]

- Fixed - New Project bug
- Added - Organ, 8Bit controls
- Added - New UI could be buggy as hell

# 0.9.29 [11-30-2017]
 
- Added - New Project (blank)
- Added - Import/Export Sound
- Added - Create empty machine
- Added - Create machine from preset
- Note - This build is highly experimental, stable one will be around on Monday or so.

# 0.9.28 [11-29-2017]

- Fixed - Is follow not available for 32/64 in 1 measure 1X.
- Added - MachineSelect, MuteSolo bars to song matrix screen.
- Added - VU now monitors signal when sequencer is not playing.
- Fixed - Note move-create would allow longpress if not moved.
- Fixed - Note move/create would not remove the initial note down, so undo only removed the moved position.
- Added - Double tap on machinebutton to switch from Mixer to Pattern and Pattern to Mixer (focuses the Param page).
- Added - Ability to record notes with the audition keyboard when record is activated.
- Added - Audition keyboard for mixer and pattern view.
- Fixed - Piano Roll - Zoom sometimes would not show scrollbars.
- Added - Color option for Macro Page in page edit popup.
- Fixed - Crash when on a macro page and selecting a pattern or machine.
- Fixed - Piano Roll - keyboard note active stuck.
- Fixed - Piano Roll - Audition would play mute notes.
- Fixed - Remove length limit on beatbox notes.
- Fixed - Changing Key/Scale does not honor note mute (re adds the note).

# 0.9.27 [11-27-2017]

- Added - More bugs, not really a stable release for scroll and other things.
- Changed - Major UI work, pretty much it for the design now.
- Added - Multi - not audition on piano roll move.
- Fixed - Refactored Piano Roll rendering, 5X speed increase.
- Added - Tempo label in front of pattern name in display.
- Fixed - Crash bug setting zoom which would crash setting resolution.

# 0.9.26 [11-21-2017]

- Added - Beat markers in Piano Roll.
- Fixed - Scroll bar shows in zooms that don't scroll.
- Fixed - isFollow beat calc incorrect for zoom levels.
- Added - Hookup command labels to status when undo/redo is executed.
- Fixed - Audition needs smaller drag buffer.
- Fixed - Control touch down shows status value and path.
- Fixed - Effect add/remove control needs X or some indication it removes.
- Fixed - 32/64 resolution, measure bar renders based on actual number of measures.

# 0.9.25 [11-19-2017]

- Fixed - Various bugs, to little to mention.
- Added - 1x, 2x, 4x and 8x Zoom factors.
- Fixed - Pan - isFollow sync bug. If pan is enabled when is follow is set, it will still be enabled when is follow is unset.
- Added - Added back 32/64 note resolution.
- Fixed - PianoRoll - Initial scroll positions.
- Added - LoadPreset action in machine control popup. (Modular is not supported at this time)

# 0.9.24 [11-18-2017]

- Fixed - Measure DND copies and pastes keys but is not inserted into the undo stack.
- Added - Undo/Redo progress bars to show how many items are in each buffer.
- Added - Right Drawer, Pattern view - number of selected notes status text.
- Changed - Machine, Pattern, Song Section edit(long press) to popup actions lists.
- Fixed - Piano Roll scrolling logic, should be more stable with undo/redo positioning.
- Fixed - Scroll bar not following in audition, selection mode.
- Fixed - Pattern select control, long press duration to 1.5 seconds, 0.5 would cause dialog to show to easily.
- Fixed - Initial section play, loop points are not set.
- Fixed - Hold down to audition and then sustain a note and let go so its still sustaining.
- Fixed - Only one note on indication in keyboard.
- Added - Note Clear selection.
- Fixed - DND measure undo/redo
- Fixed - Polyphony in Volume control page.

# 0.9.23 [11-17-2017]

- Added - Application Full screen toggle mode in right drawer.
- Fixed - Crash when settings were adjusted and tapping on piano roll after applying settings.
- Added - Piano Roll - Note audition mode.
- Fixed - Various bugs.

# 0.9.21 [11-16-2017]

- Fixed - Piano Roll - setting velocity of mutes notes would un mute and leave note's audio in broken on state.
- Added - Piano Roll Move mode, Move moves selection, Duplicate, duplicates selection instead of moving.
- Added - Piano Roll pan setting per pattern.
- Added - Note Mute dialog, apply mute operation to selected or all notes.
- Fixed - Piano Roll Pan - panning in the piano roll, keyboard follows and scroll positions saved.
- Fixed - Piano Roll touch bug, invalid notes were in selection and copied, then move/velocity operations would crash.
- Fixed - Load Project bug that would leave piano roll empty and cause crash on touch.
- Fixed - Copy/Cut/Paste bug that leaves options inaccessible.

# 0.9.20 [11-15-2017]

- Changed - UI stuff, button placements, pretty concrete now.
- Added - Piano Roll note mute.
- Fixed - Piano Roll bugs, other things.
- Added - Piano Roll Move/Velocity enable for create, edit note mode.

# 0.9.19 [11-14-2017]
- Added - Setting - Piano Roll > UI > Auto scroll speed.
- Fixed - Piano Roll selection/move/drag, Major performance increase.
- Fixed - Bassline OSC - add index 2 for custom waveform.
- Added - Mixer pan control under volume slider.
- Added - Main Menu - Help
- Added - Project - Save As menu item.
- Added - Main Menu - Export sub menu.
- Added - Setting Mixer > UI > Focus soloed machine.

# 0.9.18 [11-09-207]

- Fixed - Removed swipe gestures from drawers.
- Added - Experimental 128th resolution.
- Added - Selection Modes Invert, Randomize Selection, Random Select
- Added - Global Velocity in App Tools top drawer
- Added - Whole, Half notes to resolution popup, graphics still messed but grid works.
- Added - Piano Roll - Undo.
- Added - Piano Roll - multi note lengthen.
- Added - Piano Roll - Note mute.
- Added - Piano Roll - select pitch range.
- Changed - Piano Roll - select none/all same button.
- Added - Piano Roll note length memory.
- Added - Piano Roll Selection (lasso, time, multi.
- Added - Piano Roll - snap toggle button and impl.
- Added - Piano Roll - Quantize toggle and impl.
- Added - Piano Roll - v/h scroll memory per pattern.
- Added - Piano Roll move, set start, end note.
- Fixed - Regression Beatbox sample load NPE.

# 0.9.8 [10-30-2017]

- Fixed - Bug - one measure does not allow dnd from position control.
- Added - Pattern is follow for each pattern.
- Added - Automation now paste/replace/clear with position dnd operation.
- Fixed - Bug - dragging an empty measure over one that had notes in it.
- Fixed - Section resize, item looses color.
- Fixed - SongMode - if playing when saved, song mode still enabled when project loaded.
- Fixed - Section - rewind needs to restart at section start.
- Added - When dnd position control, switch to pattern actions.
- Fixed - Mixer - update remote controls when samples are loaded.
- Fixed - Favorites don't work in Beatbox multi sample load.
- Fixed - Copy not enabled if a non selected machine has pattern data.
- Added - Double pattern dialog.
- Fixed - Bug - project load crash.
- Fixed - Bug - ReferenceError 1069 - lfo's in a padsynth.
- Added - Pattern position drag and drop, Move, Paste, Clear and Paste, Clear (drop on X).
- Fixed - Mixer high, mid, low knob order.
- Fixed - SVFilter bug, removed cut_mod since it doesn't exist.
- Fixed - Modular DADSR order.

# 0.9.5 [10-27-2017]

- Fixed - Changing machines would cause a null pointer relating to Mixer.
- Added - Setting - General > UI > Status Display duration.
- Added - Show status when adding note, adjusting velocity.

# 0.9.4 [10-26-2017]

- Fixed - Crash loading custom Templates.
- Fixed - Song - DND needs to show blue drag indicator trail.
- Added - Song trash icon for section item removal.
- Fixed - Setting color keyboard change is not refreshing UI.

# 0.9.3 [10-26-2017]

- Added - Show indication of has notes for whole global pattern.
- Added - Pattern Copy/Paste Dialog.
- Fixed - Clear Pattern/Machine clears all notes, automation and resets shuffle of selected pattern.
- Added - Save as .caustic tied to config property, "saveAsCaustic":true
- Added - Global action screen (moved scale, scale key and time signature to this screen).
- Updated - Some minor/major UI placement and metric changes.
- Added - Action icons.

# 0.9.2 [10-24-2017]

- Fixed - Master delay controls.
- Added - Pattern velocity memory toggle in pattern actions.
- Fixed - Short note non editable creation.
- Fixed - StaticFlanger error on add effect.
- Fixed - SawSynth, OSC check (labels).
- Fixed - Change to pattern mode from song when stopped.
- Fixed - No Pattern data in selected pattern, disable copy.
- Fixed - No patterns in song, song sections, disable menu item for export.
- Fixed - Error 1009 - AbstractUIController/contentManager_cancelHandler() .
- Fixed - Keyboard - multi touch = stuck notes.
- Fixed - Menu button - full hit area.
- Fixed - PatternState - pattern select toggle not showing bar.

# 0.9.1 [10-20-2017]

- Added - Add key and scale buttons to pattern actions.
- Added - Double tap on pattern button takes you to the pattern (Mixer, Song).
- Fixed - Changing scale not updating piano roll.
- Changed - PianoRoll deceleration rate (faster), min drag distance (shorter).
- Fixed - Added assert for null pointer on initial scroll of piano roll keyboard(may not be fixed just yet).
- Fixed - OrientationEventHandlers null pointer when device rotated.
- Added - Toast popups re-enabled.

# 0.9.0 [10-19-2017]
- Initial beta release.

