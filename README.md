Fix output paths, voice clone, captions and audio QA

- Save relative output files to ~/reel-ai-output
- Require COQUI_TOS_AGREED=1 for voice cloning in MCP
- Keep library prints off MCP stdout
- Fix SRT millisecond rounding
- Skip script match when Roman and Devanagari differ
- Handle silent audio in QA report
- Update install steps in README

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_0191F1Hc3CJN7sf93KFiqnPq