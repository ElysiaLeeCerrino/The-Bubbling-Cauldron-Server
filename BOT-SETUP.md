# Bot Setup

## Shared Bot Role

All bots should be assigned the **🤖 Server Bots** role (`#5865F2`) for easy organisation.

## Planned / Active Bots

| Bot | Intended Use |
|-----|--------------|
| Sesh | Events and RSVPs |
| NotifyMe | Social media stock updates |
| Carl-bot | Reaction roles and automation |
| Dyno | Moderation |

## Bot Setup Checklist

- [ ] Invite the required bots
- [ ] Assign the **Server Bots** role
- [ ] Configure each bot individually
- [ ] Give each bot **only** the permissions it needs
- [ ] Test commands
- [ ] Test event creation
- [ ] Test notifications
- [ ] Check that bots cannot access unnecessary private channels

## Security Notes

- One shared role is useful for organisation, but individual bot permissions still need careful checking.
- **Do not** give all bots Administrator or unrestricted Manage Roles permissions.
- Regularly audit bot permissions, especially after adding new bots or changing channel structure.
- Never store bot tokens in this public repository.
