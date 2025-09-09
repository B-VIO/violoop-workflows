# Violoop Workflows

Community-contributed automation workflows for Violoop Pro's "folder-as-agent" system.

## What are Workflows?

Workflows are automated pipelines that trigger on events (file drops, schedules, webhooks) and execute a series of actions with optional approval gates.

## Quick Start

1. Browse workflows in the `workflows/` directory
2. Copy desired workflow to your Violoop Pro device
3. Configure via Desktop app or edit JSON directly
4. Drop files in the designated folder to trigger

## Workflow Structure

```json
{
  "name": "Video Transcoder",
  "version": "1.0.0",
  "trigger": {
    "type": "folder_watch",
    "path": "/VioloopTasks/Transcode"
  },
  "steps": [
    {
      "name": "Check Format",
      "action": "shell",
      "command": "ffprobe -v quiet -print_format json '${input}'",
      "approval": "auto"
    },
    {
      "name": "Transcode",
      "action": "shell",
      "command": "ffmpeg -i '${input}' -c:v libx264 -crf 23 '${output}'",
      "approval": "required",
      "risk_level": "medium"
    }
  ]
}
```

## Available Workflows

### Media Processing
- **video-transcode**: Convert videos to H.264
- **audio-extract**: Extract audio from videos
- **image-resize**: Batch resize images
- **pdf-compress**: Compress PDF files

### Development
- **git-auto-commit**: Auto-commit file changes
- **test-on-save**: Run tests when files change
- **deploy-on-push**: Deploy on git push
- **dependency-update**: Update project dependencies

### System Maintenance
- **backup-daily**: Daily backup to NAS
- **log-cleanup**: Clean old log files
- **disk-monitor**: Alert on low disk space
- **service-health**: Check service status

### AI & Automation
- **summarize-documents**: AI document summary
- **transcribe-audio**: Speech-to-text
- **code-review**: AI code review
- **translate-text**: Multi-language translation

## Creating Workflows

See [docs/creating-workflows.md](docs/creating-workflows.md) for the complete guide.

### Basic Template
```json
{
  "name": "My Workflow",
  "version": "1.0.0",
  "description": "What this workflow does",
  "author": "Your Name",
  "trigger": {
    "type": "folder_watch|schedule|webhook|manual"
  },
  "variables": {
    "key": "default_value"
  },
  "steps": [
    {
      "name": "Step Name",
      "action": "shell|file|network|agent",
      "approval": "auto|required",
      "retry": {
        "attempts": 3,
        "delay_ms": 1000
      }
    }
  ]
}
```

## Contributing

1. Fork this repository
2. Create your workflow in `workflows/category/name.json`
3. Add documentation in `workflows/category/name.md`
4. Test on your Violoop Pro device
5. Submit a pull request

## Testing Workflows

```bash
# Validate syntax
npm run validate workflows/media/video-transcode.json

# Dry run (preview without execution)
npm run test workflows/media/video-transcode.json --input sample.mp4
```

## Security Notes

- All workflows require approval for dangerous operations
- Network access is restricted by default
- File operations are sandboxed to designated folders
- Review workflows before installation

## License

MIT - See individual workflow files for specific licenses