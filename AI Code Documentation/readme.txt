api token:HF_TOKEN=YOUR_TOKEN_HERE




def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)

result = generate_documentation(sample_code)
print(result)