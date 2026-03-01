# Operations and Safety

## Safe operating checklist
- Confirm OAuth scope is only what you need.
- Keep `.env` and `data/tokens.json` private.
- Monitor terminal logs for repeated API/auth failures.
- Review generated replies periodically.

## Reset actions
### Re-run comment history
Delete `data/replied.json` to allow replying again to old comments.

### Re-authenticate Google OAuth
Delete `data/tokens.json`, then restart and run auth flow again.

## Recommended runtime practice
- Start in a controlled test period.
- Validate skip reasons printed in logs.
- Check YouTube Studio comments after a few cycles to verify behavior.
