### To do
- [ ] create BaseApplication class
- [ ] move InternetConnectionStateListener instance to BaseApplication class or create Provider
- [ ] if moving InternetConnectionStateListener instance to BaseApplication class won't fix RoomLocator activity example, try turning off and turning on WiFi connection in background service
- [ ] Write Unit Tests (Consider Robolectric or built-in Android SDK default Test Cases)
- [ ] Do research about publishing libraries in Maven Central repository
- [ ] Update documentation
- [ ] Create several example projects instead of one big example

### Done
- [x] Add event bus
- [x] Create ConnectivityStatusChangedEvent
- [x] Adding possibility to subscribe for the event anywhere in the project
- [x] Create library project and sample application project using library