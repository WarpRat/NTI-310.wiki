What does LDAP stand for?
>Lightweight Directory Access Protocol

Why is it used in large production environments?
>To centrally manage user authentication and access to all systems to ease creation and deletion of user accounts and centrally audit who is accessing which systems.

What does it do?
>Stores information like user name, email, phone number, office location, passwords, and other information about users in an organization. It also can store basic information about the business structure of a company based on Organizational Units.

What is Kerberos?
>~~A three headed dog that guards Hades~~ A ticket based authentication system that uses symmetric key cryptography.

Why is it used in production?
>It's very secure - by requiring an encrypted channel to work and using encrypted tickets, it provides "double" protection against having to send passwords over a vulnerable link. It's also useful for connecting a Linux/Unix system to an Active Directory realm.

What does it do?
>The currently authenticated user requests a ticket from a Kerberos server. The server responds with two tickets containing the session key to be used between the client and server. One of the tickets is encrypted with the user's secret key - by decrypting this key the user proves that they are who they say they are (or at least have that user's password). The combination of these two tickets can now be used to authenticate against services that are configured for kerberos authentication.