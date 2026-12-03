use_relative_paths = True

vars = {
  # This exists so that upstream projects can control it.
  'checkout_instrumented_libraries': True,

  # condition to allowlist deps for non-git-source processing.
  'non_git_source': 'True',
}

deps = {

  'binaries': {
      'dep_type': 'gcs',
      'condition': 'checkout_instrumented_libraries and non_git_source',
      'bucket': 'chromium-instrumented-libraries',
      'objects': [
          # msan-chained-origins-resolute-lib
          {
              'object_name': 'cceb880da15e037683c87f5a9e5014ca398b51b92cdb72848d156330adadcae1',
              'sha256sum': 'cceb880da15e037683c87f5a9e5014ca398b51b92cdb72848d156330adadcae1',
              'size_bytes': 586957830,
              'generation': 1796295929952698,
          },
          # msan-no-origins-resolute-lib
          {
              'object_name': '0d0bd432b3a8581db70d11dd0550577e89c004ae480bbe86c7669febf2f1dae6',
              'sha256sum': '0d0bd432b3a8581db70d11dd0550577e89c004ae480bbe86c7669febf2f1dae6',
              'size_bytes': 563154248,
              'generation': 1796295936404532,
          },
      ],
  },
}
