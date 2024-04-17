# CDK Errors

## With Object Created event, don't write put event... :( 

       # Set up the trigger from the S3 bucket to the Lambda
        lambda_fn.add_event_source(lambda_event_sources.S3EventSource(
            bucket,
            events=[s3.EventType.OBJECT_CREATED],
        ))
        
<img width="1239" alt="image" src="https://github.com/deepjyotk/lf1-image-indexing/assets/45242325/91a7bcd0-4e73-4e55-8ed3-069d7ed5b9f5">
