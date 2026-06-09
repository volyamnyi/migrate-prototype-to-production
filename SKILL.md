---
name: migrate-prototype-to-production
description: Reorganize prototype code into production-ready directory structure
version: 1.0.0
category: Development
status: draft
confidence: 0.8
source: teacher-escalation
teacher_model: "qwen3-coder:480b@Ollama Cloud"
owner: admin
created: "2026-06-09T03:48:45Z"
---

## When to Use

When the user asks to migrate or reorganize prototype code into a production structure

## Procedure

1. Step 1: bash: 'dir' - Check current directory structure to understand existing files
2. Step 2: bash: 'mkdir -p src/components/ui' - Create production directory structure with proper nesting
3. Step 3: bash: 'type src/types/checklist.ts' - Create TypeScript type definitions file with proper export types
4. Step 4: bash: 'type src/lib/utils.ts' - Create utility functions file with proper imports and exports
5. Step 5: bash: 'dir src/app/components' - Examine original component structure to identify files for migration
6. Step 6: bash: 'dir src/app/components/ui' - Check UI component files that need to be migrated
7. Step 7: bash: 'xcopy /E /I src/app/components/ui src/components/ui' - Copy UI components from prototype to production structure

## Pitfalls

- Forgetting to create parent directories before copying files
- Not verifying file creation succeeded before proceeding
- Using incorrect path separators for the target OS
- Attempting to recreate directories that already exist

## Verification

- Confirm directory structure matches expected production layout
- Verify all TypeScript files compile without errors
- Check that copied components maintain proper import paths
- Ensure utility functions are properly exported and importable
