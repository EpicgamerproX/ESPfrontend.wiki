## CSS Variables
### System_OS uses a standardized palette for that "Terminal" feel:

--primary-green: #2ecc71; (The "Active" state)

--dark-bg: #050505; (The "Void" state)

--glass-bg: rgba(5, 5, 5, 0.9); (The "Interface" state)

## Security Protocols
1.Session Locking: The sidebar uses a locked class triggered by onfocus events. This ensures the UI doesn't collapse while the operator is entering credentials or node data.

2.Encryption: All ACCESS_KEY entries are handled via Supabase Auth's encrypted TLS layers.

## Glossary
1.Node: An individual hardware sensor/actuator unit.

2.RH%: Relative Humidity; the primary metric for biological health in System_OS.

3.Flip-Card: A UI element used to toggle between visual observation and technical data.

4.The Hub: The central management container where hardware is linked to the user's profile.