rabbitmq proposal — sept 2025 arch review

idea: async transfer status + audit fan-out instead of rest POST to data-exports.

rejected — ops overhead, debugging pain, ordering guarantees messy.

what we did: rest audit 202 + buffer in exports service.

old terraform branches with queue config never merged.
